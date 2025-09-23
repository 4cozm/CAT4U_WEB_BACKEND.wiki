<주요 API 구조 및 호출 예시>

## 웹 사이트 접속시 사용하는 이브 ESI API 권한은 아래와 같습니다.
1. public data: 공개 정보 접근
2. read_skills: 캐릭터의 스킬 현황 조회
3. ui.open_window: 인게임 창 열기 기능 (데이터 읽기 불가)
4. esi-characters.read_corporation_roles.v1 코퍼레이션 직책 확인



## 1) `GET /api/esi/login`
CCP 로그인 페이지로 **302 리디렉션**합니다. 서버 세션에 `state`를 저장합니다.

**요청**
```text
GET /api/esi/login
```

**응답**
```http
302 Found
Location: https://login.eveonline.com/v2/oauth/authorize?response_type=code&redirect_uri=...&client_id=...&scope=...&state=...
```

**비고**
- 세션에 저장된 `state`는 콜백에서 일치 검증에 사용됩니다.

---

## 2) `GET /api/esi/callback`
CCP가 리디렉션하는 콜백 엔드포인트입니다. `code`, `state`를 검증 후 **JWT 발급 → httpOnly 쿠키(`access_token`) 설정 → 환경별 리디렉션**을 수행합니다.

**요청**
```text
GET /api/esi/callback?code=...&state=...
```

**성공 응답**
```http
302 Found
# 개발
Location: http://127.0.0.1:3000/
# 운영
Location: https://web.cat4u.store
Set-Cookie: access_token=<JWT>; HttpOnly; Secure; SameSite=None; Path=/
```

**실패 응답**
```http
400 Bad Request  # code 없음 / state 없음 / 세션 state 없음
403 Forbidden    # state 불일치
500 Internal Server Error  # 서버 오류(토큰 교환/발급 실패 등)
```

**예시**
```http
GET /api/esi/callback?code=abc...&state=uuid...
302 Location: https://web.cat4u.store
Set-Cookie: access_token=eyJ...; HttpOnly; Secure; SameSite=None; Path=/
```

---

## 3) `GET /auth/me`
인증 미들웨어를 통과한 요청에 대해 **사용자 기본 정보 + 프로필 이미지 URL**을 반환합니다. (외부 ESI 호출 없이 `characterId`로 직접 URL 생성)

**요청**
```http
GET /auth/me
Cookie: access_token=<JWT>   # 브라우저는 httpOnly 쿠키이므로 JS에서 접근 불가
```

**성공 응답 (200)**
```json
{
  "ok": true,
  "id": 2117712894,
  "name": "<nickName>",
  "portrait": "https://images.evetech.net/characters/2117712894/portrait?size=128"
}
```

**실패 응답**
```http
401 Unauthorized         # JWT 미들웨어 인증 실패(쿠키 없음/만료 등)
500 Internal Server Error
```

**cURL 예시**
```bash
curl -i   -H "Cookie: access_token=<JWT>"   https://api.cat4u.store/auth/me
```

---

## 환경 변수
```text
ESI_CLIENT_ID
ESI_CALLBACK_URL
ESI_SCOPE
JWT_SECRET
isDev=true|false
```

---

## 참고
- `/auth/me`는 다음 규칙으로 프로필 이미지 URL을 생성합니다:  
  `https://images.evetech.net/characters/{characterId}/portrait?size=64|128|256|512`
- `/auth/*` 경로는 캐시 방지를 권장합니다:  
  `Cache-Control: no-store`
- CORS가 필요한 경우 `Access-Control-Allow-Origin`을 **정확한 웹 도메인**으로 설정하고 `credentials: true`를 허용하세요.
