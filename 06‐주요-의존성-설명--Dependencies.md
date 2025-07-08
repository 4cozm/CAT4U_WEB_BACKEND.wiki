이 문서는 CAT4U 웹 프로젝트에서 사용하는 주요 의존성(dependencies)에 대해 설명합니다.  


---

## ✅ 의존성 목록

| 패키지 이름 | 설명 |
|-------------|------|
| **express** | Node.js 기반 웹 프레임워크로, HTTP 요청/응답 처리 및 라우팅 기능을 제공 |
| **dotenv** | `.env` 파일에서 환경변수를 불러와 프로젝트 설정을 쉽게 관리할 수 있게 해줌 |
| **mysql** | MySQL 데이터베이스와 Node.js를 연동할 수 있도록 해주는 드라이버 |
| **jsonwebtoken** | JWT(Json Web Token)를 생성하고 검증하여 로그인 인증/인가 기능을 구현할 때 사용 |
| **bcrypt** | 사용자의 비밀번호를 안전하게 해시 처리하기 위한 암호화 라이브러리 |
| **uuid** | 고유 식별자를 생성할 때 사용하는 패키지. 유일성 보장에 사용 |
| **winston** | 로깅 라이브러리. 개발 환경에서는 콘솔 출력, 운영 환경에서는 파일 저장 또는 Discord Webhook으로 알림 |
| **prettier** | 코드 스타일을 자동으로 포맷팅해주는 도구. 팀원 간 일관된 코드 스타일 유지에 도움 |
| **jsdoc** | 주석을 기반으로 API 문서를 자동 생성할 수 있도록 해주는 도구 |

---


## ✅ devDependencies 목록

| 패키지 이름 | 설명 |
|-------------|------|
| **nodemon** | 서버 코드가 변경될 때 자동으로 재시작해주는 도구. 없으면 수정할 때 마다 재시작 해야해서 손가락 다 뿌러짐 |
| **eslint** | 코드에서 문법 오류, 스타일 문제 등을 분석하는 정적 검사 도구. 팀 규칙을 통해 코드 품질 통제 |
| **eslint-config-prettier** | `Prettier`와 `ESLint`의 충돌을 방지하기 위한 설정 프리셋. 두 도구를 병행할 때 사용 |
| **eslint-plugin-prettier** | `Prettier`의 포맷 규칙을 `ESLint` 내부 규칙처럼 실행할 수 있게 해줌. 하나의 검사기로 통합 가능 |
| **prettier** | 코드 스타일을 자동으로 포맷팅해주는 도구. 들여쓰기, 따옴표, 세미콜론 등을 자동 정리 |
| **husky** | Git의 hook 기능을 제어할 수 있게 해주는 도구. 커밋/푸시 전에 특정 명령 수행 가능, 우리는 자동으로 문법 검사 + 예쁘게 정렬 해주도록 구성 |
| **lint-staged** | 수정을 한 파일만 선별적으로 문법 검사 + 예쁘게 정렬 기능을 수행 하도록 함. 빠르고 효율적인 코드 검사 가능 |

---


📚 참고 자료 - 목적 없이 읽으면 개발 재미 없어짐

[Express 공식 문서](https://expressjs.com/)

[dotenv 사용법](https://www.npmjs.com/package/dotenv)

[Redis 개요](https://redis.io/docs/)

[JWT 공식 사이트](https://jwt.io/)

[bcrypt 소개](https://www.npmjs.com/package/bcrypt)

[uuid 설명](https://www.npmjs.com/package/uuid)

[winston 로깅 사용법](https://github.com/winstonjs/winston)

[Prettier 공식 문서](https://prettier.io/docs/en/index.html)

[JSDoc 공식 문서](https://jsdoc.app/)
