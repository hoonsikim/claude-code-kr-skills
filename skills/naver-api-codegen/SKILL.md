---
name: naver-api-codegen
description: 네이버 개발자센터 API(검색·지도·로그인)의 인증·요청·에러처리 보일러플레이트를 프로젝트 언어에 맞게 생성한다. Client ID / Client Secret 헤더, OAuth 2.0 콜백, Geocoding/Directions 호출까지 한 번에. 사용자가 "네이버 검색 API 붙여줘", "네이버 지도 연동해줘", "네이버 로그인 OAuth 만들어줘", "/naver-api-codegen" 발화 시 호출.
---

# naver-api-codegen

네이버 개발자센터(developers.naver.com)에서 제공하는 공식 API를 호출하는 보일러플레이트를 생성한다. 인증 헤더·환경변수·에러 응답까지 한국 운영 환경에서 바로 쓸 수 있게.

## 지원 API

| 카테고리 | 엔드포인트 | 비고 |
|---|---|---|
| 검색 | `openapi.naver.com/v1/search/{type}.json` | blog, news, book, shop, image, kin, encyc, cafearticle, webkr, doc, local |
| 지도 (Cloud) | `naveropenapi.apigw.ntruss.com/map-geocode/v2/geocode` | 주소 → 좌표 |
| 지도 (Cloud) | `naveropenapi.apigw.ntruss.com/map-reversegeocode/v2/gc` | 좌표 → 주소 |
| 지도 (Cloud) | `naveropenapi.apigw.ntruss.com/map-direction/v1/driving` | 자동차 경로 |
| 로그인 | `nid.naver.com/oauth2.0/authorize` + `nid.naver.com/oauth2.0/token` | OAuth 2.0 |

## 절차

1. 사용자 의도 파악
   - "검색"·"블로그"·"뉴스" → 검색 API
   - "지도"·"주소"·"좌표"·"길찾기" → 지도 API (NCP Cloud Outbound 사용)
   - "로그인"·"소셜 로그인"·"OAuth" → 네이버 로그인
2. 프로젝트 언어 감지
   - `package.json` 있으면 Node.js (fetch / axios)
   - `requirements.txt` / `pyproject.toml` 있으면 Python (requests / httpx)
   - 둘 다 있으면 사용자에게 묻는다
3. 환경변수 스캐폴딩 — `.env.example` 갱신
   - 검색: `NAVER_CLIENT_ID`, `NAVER_CLIENT_SECRET`
   - 지도: `NCP_API_KEY_ID`, `NCP_API_KEY` (네이버 클라우드 플랫폼 — 일반 검색과 키 체계 다름)
   - 로그인: `NAVER_LOGIN_CLIENT_ID`, `NAVER_LOGIN_CLIENT_SECRET`, `NAVER_LOGIN_CALLBACK_URL`
4. 모듈 생성 — 단일 책임 함수 1~3개
5. 사용 예시 짧게 (주석 X — README 또는 별도 파일로)

## 인증 헤더 — 절대 헷갈리지 말 것

검색 API:
```
X-Naver-Client-Id: <NAVER_CLIENT_ID>
X-Naver-Client-Secret: <NAVER_CLIENT_SECRET>
```

지도 API (NCP Cloud Outbound, 2024년 이후 신규):
```
X-NCP-APIGW-API-KEY-ID: <NCP_API_KEY_ID>
X-NCP-APIGW-API-KEY: <NCP_API_KEY>
```

> 구 `X-Naver-Client-Id` 헤더로 지도 API 호출하면 401. 네이버 일반 개발자센터 키와 네이버 클라우드 플랫폼 키는 별도다.

로그인 (OAuth 2.0):
```
GET https://nid.naver.com/oauth2.0/authorize
  ?response_type=code
  &client_id=<...>
  &redirect_uri=<encoded callback>
  &state=<CSRF token>

POST https://nid.naver.com/oauth2.0/token
  grant_type=authorization_code
  &client_id=<...>
  &client_secret=<...>
  &code=<received code>
  &state=<same as above>
```

## Node.js 보일러 (검색 예시)

```typescript
// src/lib/naver-search.ts
const SEARCH_BASE = 'https://openapi.naver.com/v1/search';

export type NaverSearchType = 'blog' | 'news' | 'book' | 'shop' | 'image' | 'kin' | 'encyc' | 'cafearticle' | 'webkr' | 'doc' | 'local';

export interface NaverSearchOptions {
  query: string;
  display?: number;
  start?: number;
  sort?: 'sim' | 'date';
}

export async function searchNaver<T = unknown>(
  type: NaverSearchType,
  opts: NaverSearchOptions,
): Promise<{ total: number; items: T[] }> {
  const clientId = process.env.NAVER_CLIENT_ID;
  const clientSecret = process.env.NAVER_CLIENT_SECRET;
  if (!clientId || !clientSecret) {
    throw new Error('NAVER_CLIENT_ID / NAVER_CLIENT_SECRET 환경변수가 비어있다.');
  }

  const params = new URLSearchParams({
    query: opts.query,
    display: String(opts.display ?? 10),
    start: String(opts.start ?? 1),
    sort: opts.sort ?? 'sim',
  });

  const res = await fetch(`${SEARCH_BASE}/${type}.json?${params.toString()}`, {
    headers: {
      'X-Naver-Client-Id': clientId,
      'X-Naver-Client-Secret': clientSecret,
    },
  });

  if (!res.ok) {
    const body = await res.text();
    throw new Error(`Naver search ${type} ${res.status}: ${body}`);
  }
  return res.json() as Promise<{ total: number; items: T[] }>;
}
```

## Python 보일러 (지도 Geocoding 예시)

```python
# app/lib/naver_map.py
import os
from typing import TypedDict
import httpx

GEOCODE_URL = "https://naveropenapi.apigw.ntruss.com/map-geocode/v2/geocode"


class GeocodeAddress(TypedDict):
    roadAddress: str
    jibunAddress: str
    x: str
    y: str


def geocode(query: str) -> list[GeocodeAddress]:
    key_id = os.environ.get("NCP_API_KEY_ID")
    key = os.environ.get("NCP_API_KEY")
    if not key_id or not key:
        raise RuntimeError("NCP_API_KEY_ID / NCP_API_KEY 환경변수가 비어있다.")

    res = httpx.get(
        GEOCODE_URL,
        params={"query": query},
        headers={
            "X-NCP-APIGW-API-KEY-ID": key_id,
            "X-NCP-APIGW-API-KEY": key,
        },
        timeout=5.0,
    )
    res.raise_for_status()
    return res.json().get("addresses", [])
```

## 네이버 로그인 (OAuth 2.0) — Next.js App Router 예시

```typescript
// app/api/auth/naver/route.ts
import { randomBytes } from 'crypto';
import { NextResponse } from 'next/server';

export async function GET() {
  const state = randomBytes(16).toString('hex');
  const params = new URLSearchParams({
    response_type: 'code',
    client_id: process.env.NAVER_LOGIN_CLIENT_ID!,
    redirect_uri: process.env.NAVER_LOGIN_CALLBACK_URL!,
    state,
  });
  const res = NextResponse.redirect(`https://nid.naver.com/oauth2.0/authorize?${params}`);
  res.cookies.set('naver_oauth_state', state, { httpOnly: true, sameSite: 'lax', maxAge: 600 });
  return res;
}
```

```typescript
// app/api/auth/naver/callback/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(req: NextRequest) {
  const code = req.nextUrl.searchParams.get('code');
  const state = req.nextUrl.searchParams.get('state');
  const cookieState = req.cookies.get('naver_oauth_state')?.value;
  if (!code || !state || state !== cookieState) {
    return NextResponse.json({ error: 'invalid_state' }, { status: 400 });
  }

  const tokenRes = await fetch('https://nid.naver.com/oauth2.0/token', {
    method: 'POST',
    headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
    body: new URLSearchParams({
      grant_type: 'authorization_code',
      client_id: process.env.NAVER_LOGIN_CLIENT_ID!,
      client_secret: process.env.NAVER_LOGIN_CLIENT_SECRET!,
      code,
      state,
    }),
  });
  if (!tokenRes.ok) {
    return NextResponse.json({ error: 'token_exchange_failed' }, { status: 502 });
  }
  const token = await tokenRes.json();

  const profileRes = await fetch('https://openapi.naver.com/v1/nid/me', {
    headers: { Authorization: `Bearer ${token.access_token}` },
  });
  const profile = await profileRes.json();
  return NextResponse.json({ token, profile });
}
```

## 에러 응답 핸들링

네이버 검색 API 공통 에러 (response body):
```json
{ "errorMessage": "Incorrect query request (...)", "errorCode": "SE01" }
```

| 코드 | 의미 | 대응 |
|---|---|---|
| SE01 | 잘못된 쿼리 | input validation |
| SE02 | 잘못된 display 값 | 1~100 사이로 clamp |
| SE03 | 잘못된 start 값 | 1~1000 사이로 clamp |
| SE04 | sort 값 잘못됨 | 'sim' or 'date' |
| SE05 | 검색결과 type 잘못됨 | 지원 type 체크 |
| SE06 | 검색결과 없음 | 빈 배열 정상 처리 |
| 024 | 인증 실패 | 키 재확인. 검색 vs NCP 헤더 혼동 흔함 |
| 028 | 호출 한도 초과 | 일일 25,000건 (검색 기본). 캐시·throttle |

## 한국 운영 주의

- **레이트 리밋**: 검색 API 일 25,000건. 트래픽 큰 서비스는 Redis 캐시 필수. `query` + `display` + `start` 키로 1시간 TTL이 흔한 패턴.
- **`display` 최대 100**: 100 넘기면 SE02. pagination은 `start`로.
- **지도 API 과금**: NCP Geocoding은 월 무료 한도 후 건당 과금. 자동완성·실시간 호출은 debounce 200~300ms.
- **OAuth state**: CSRF 방어 위해 state 토큰 필수. 쿠키 또는 서버 세션에 저장 후 callback에서 검증.
- **로그인 동의 항목**: 네이버 개발자센터에서 미리 권한 신청·승인 필요한 항목 있음 (이름·이메일·휴대폰 등). 미신청 항목 요청 시 profile API 응답에 누락.

## 비-목표

- 키 발급 자동화 X (네이버 개발자센터·NCP 콘솔 접속 필요 — 사용자 직접 수행).
- 프록시·중계 서버 구축 X. 키는 서버에서만 호출 (클라이언트 노출 금지).
- 비공식·undocumented endpoint 사용 X.
