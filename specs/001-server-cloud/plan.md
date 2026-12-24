# PLAN-001: 서버 · DB · 클라우드 만드는 계획

> **이 문서로 알 수 있는 것**: 서버, DB, 웹 화면, AWS를 어떤 구조로, 무엇을 써서, 어떤 순서로 만드는지.
> **상태**: 2026-12-24 기준 4절의 1 · 2 · 4 · 5단계를 만들어 [server](https://github.com/DeteCam/server) 저장소에 올렸다. 1차에서 남은 것은 3단계(앱과 잇기)와, 검토에서 찾은 고칠 것 셋이다.

무엇을 만들고 왜 필요한지는 [spec.md](spec.md)에, 일마다의 끝 조건은 [tasks.md](tasks.md)에, 날짜는 [할 일](../../할_일.md) 4절에 있다. 앱 쪽 계획은 [앱 계획](https://github.com/DeteCam/app/blob/main/specs/001-receiver-control/plan.md)이다.

## 1. 방침

1. **앱이 점검을 올리는 기능을 먼저 만든다.** 첫 목표가 점검 한 건을 가짜 수신기, 앱, 서버로 끝까지 잇는 것이기 때문이다. 웹 화면은 그다음이다.
2. **1차는 로컬 Docker에서 끝낸다.** AWS의 무료 플랜은 가입 뒤 6개월이라, 계정은 배포 직전인 2027-03에 만든다.
3. **이름을 새로 짓지 않는다.** DB 열과 주고받는 필드는 [앱 ↔ 수신기 API 필드](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_필드.md)의 이름을 그대로 쓴다.
4. **서버는 계산하지 않는다.** 위치와 신뢰도는 수신기가 낸 값을 저장만 한다.
5. **개인정보는 받을 자리를 만들지 않는다.** MAC 원본, CSI, 좌석 정보의 열이나 필드를 두지 않는다.

## 2. 폴더 구조

[server](https://github.com/DeteCam/server) 저장소를 아래처럼 나눈다.

```
backend/                    Spring Boot
  src/main/                 아래 여섯 묶음
    auth/                   로그인, 토큰, 역할
    room/                   방
    inspection/             점검, 자리, 관측 기기, 추정
    receiver/               수신기
    storage/                방 윤곽 파일 (1차 서버 폴더, 2차 S3)
    model_release/          판별 모델 등록부 (2차)
  src/test/                 API 시험, 개인정보 검사
web/                        React + TypeScript 관리 화면
fake_inspections/           지어낸 점검 세 건과 그것을 올리는 스크립트
privacy_check/              DB와 저장한 파일을 훑는 개인정보 검사
openapi.json                API 문서. 앱과 웹이 여기서 코드를 만든다
docker-compose.yml          로컬에서 백엔드와 PostgreSQL을 함께 켠다
.github/workflows/          GitHub Actions: 빌드와 시험
```

- `storage`는 파일을 두고 꺼내는 일만 한다. 1차의 폴더를 2차의 S3로 바꿀 때 다른 묶음은 고치지 않는다.
- 웹을 빌드한 파일은 처음에는 Spring Boot가 함께 내보낸다. 따로 배포할 것이 하나 준다.

## 3. 쓰는 도구

| 일 | 도구 | 버전 |
|---|---|---|
| 백엔드 | Spring Boot, Java | 4.2.1, 21 |
| 로그인 | Spring Security, JWT | 7.2.1 |
| DB에 읽고 쓰기 | Spring Data JPA | 4.2.1 |
| DB | PostgreSQL | 16 |
| API 문서 | OpenAPI. springdoc-openapi로 만든다 | 3.3.1 |
| DB 표를 바꾼 기록 남기기 | Flyway | 12.11.0 |
| 웹 화면 | React, TypeScript, Vite | 19.3.1, 5.9.3, 8.4.5 |
| 로컬에서 켜기 | Docker Compose | |
| 자동 시험 | GitHub Actions | |
| 배포(2차) | EC2 t4g.small 1대, RDS db.t4g.micro 1대, S3 버킷 1개 | |

앱과 웹은 백엔드의 OpenAPI 문서에서 만든 코드로 서버를 부른다. 버전은 첫 커밋에서 고정했다. 바꾸면 이 표도 고친다.

## 4. 만드는 순서

| 단계 | 만드는 것 | 범위 |
|---|---|---|
| 1. 뼈대 | 저장소, Docker로 켜기, 표 7개, 자동 시험 | 1차 |
| 2. 점검 올리기 | 로그인, `/rooms`, `/inspections`, 자리 · 관측 기기 · 추정, 방 윤곽 | 1차 |
| 3. 앱과 잇기 | 가짜 수신기로 마친 점검 한 건 받기(첫 목표) | 1차 |
| 4. 조회와 웹 화면 | 점검 목록과 상세, 조회 제한, 웹 화면 3개 | 1차 |
| 5. 개인정보 검사 | DB와 파일을 훑는 스크립트 | 1차 |
| 6. AWS에 올리기 | 계정, EC2 · RDS · S3, HTTPS | 2차 |
| 7. 모델 배포 | `model_release` 표, 최신 모델 정보와 내려받기 | 2차 |

- **1차**는 2026-12부터 2027-02까지, **2차**는 2027-03이다. 2027-04 데모 발표에서 점검 목록과 상세를 보인다.
- 갱신 토큰, 열람자 역할, 기관, PDF 보고서, 부하 시험은 나중이다. 전체 범위는 spec.md 3절에 있다.
- 1 ~ 3단계는 앱의 첫 목표와 맞물린다. 앱이 올리는 차례는 spec.md 8절에 있다.

## 5. 확인하는 방법

| 무엇으로 | 무엇을 보나 |
|---|---|
| API 시험(GitHub Actions) | 같은 점검을 두 번 올리면 1건(FR-2), 남의 점검은 403(NFR-2), 토큰이 없으면 401 |
| 한도 시험(GitHub Actions) | 2 MB를 넘는 요청은 413, 5분 안의 열한 번째 로그인은 429 |
| 필드 문서의 예시 값 | 올린 값을 다시 받으면 이름과 값이 그대로다 |
| 개인정보 검사 스크립트 | DB 열과 저장한 파일에 MAC 원본, CSI, 캡처가 없다(NFR-1) |
| 가짜 수신기와 앱 | 점검 한 건이 끝까지 간다 |
| 전체 시연(V6) | 서버를 끄고도 점검이 끝나고(FR-1), 나중에 올라간다 |

V6은 [AGENTS.md](../../AGENTS.md) 7장의 마지막 검증 단계다. 서버는 위치 정확도(G2, G4)의 합격과 상관이 없다.

## 6. 정한 것과 남은 것

Spring Boot의 세부 버전, 처음 보는 수신기를 등록하는 방법, 첫 계정을 만드는 방법, 방 윤곽 파일의 형식은 만들면서 정했다. 고른 것과 이유는 [server README](https://github.com/DeteCam/server/blob/main/README.md) 6절에 있다. server 저장소에서 일하는 규칙은 그 저장소의 [AGENTS.md](https://github.com/DeteCam/server/blob/main/AGENTS.md)에 있다.

아직 정하지 않은 것은 셋이다.

- **HTTPS를 어디서 받을지.** CloudFront를 쓸지는 배포할 때 고른다.
- **`hw_rev`를 적는 방법.** 관리자가 적기로 했지만 적는 화면이 아직 없다. 지금은 비워 둔다.
- **방 목록을 누구에게 보일지.** 지금은 다른 점검자가 적은 방 이름까지 보인다. 제안은 [tasks.md](tasks.md) 2절에 있다.
