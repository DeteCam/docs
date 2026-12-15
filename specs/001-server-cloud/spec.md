# SPEC-001: 서버 · DB · 클라우드 (점검 기록, 모델 · 보정표 배포, 웹 관리 화면)

- 상태: **설계 (2026-11-27, 2026-12-15에 1차 범위를 나눔)**. 구현 전. 서버 코드는 구현할 때 새 저장소(`DeteCam/server`) 하나에 `backend`와 `web` 두 폴더로 둔다. 지금은 만들지 않는다.
- 기준: [AGENTS.md](../../AGENTS.md)(R9 기기 사이는 무선, R10 · R11 좌석 정보 · 좌석마다 기기 금지), [SPEC-000](../000-system/spec.md)(NFR-8 노트북 없이 수신기와 폰만으로 동작), 앱 ↔ 수신기 [API 계약](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_계약.md). 앱이 서버와 주고받는 일은 [app SPEC-003](https://github.com/DeteCam/app/blob/main/specs/003-server-sync/spec.md)에 있다.
- 바뀐 이유: 종합설계는 프론트엔드 · 백엔드 · DB · 클라우드를 모두 갖춰야 한다(2026-2 설명회: "단일 앱만 개발 불가, 앱은 반드시 서버와 연동"). 지금까지는 수신기와 앱만 설계했다.
- 2026-12-15에 바뀐 것: 사용자 요청(2026-12-15: 바깥 검토 두 편을 바탕으로 설계를 개선해 반영)에 따라 1차 범위(0절)를 나눴다. 기술은 그대로이고, 1절부터는 나중 범위까지 넣은 전체 설계다. 함께 고친 것: 수신기로 넘기는 것은 판별 모델만(FR-3), 보고서는 화면으로 대신(FR-4), 자리 종류 값(`spot.kind`), `calibration`의 열, 모델 파일 형식, 접근 제어(NFR-2), 비용(NFR-4).

## 0. 1차 범위 (2026-12-15)

기술(Spring Boot 3, PostgreSQL · AWS RDS, S3, React + TypeScript, EC2)은 바꾸지 않는다. 학교에 낸 계획서에 적은 그대로다. 한 번에 만드는 범위만 줄인다. 줄인 범위에서도 종합설계의 네 조건이 모두 보인다. AWS는 EC2 · RDS · S3, DB는 PostgreSQL 표 7개, 백엔드는 Spring Boot, 프론트엔드는 React 화면이다. 1절부터는 나중 범위까지 넣은 전체 설계이고, 만드는 순서는 아래 표를 따른다.

| 구분 | 1차 범위 | 2차(2027-03 배포 때) | 나중으로 미룸 |
|---|---|---|---|
| AWS | EC2 1대(Docker로 Spring Boot), RDS PostgreSQL 1대(가장 작은 단일 AZ), S3 버킷 1개 | | ECS Fargate, FCM, CloudWatch 경보. CloudFront는 HTTPS용으로 쓸지 고른다 |
| 백엔드 | 서버 1개. JWT 접근 토큰만(수명 24시간, 시작값). 역할은 관리자와 점검자 | | 갱신 토큰, 열람자 역할, 기관 단위 접근 제한, k6 부하 시험 |
| DB 표 | 7개: app_user, receiver, room, inspection, spot, device_obs, estimate. 확인 결과(finding)는 estimate의 열로 둔다 | model_release, calibration을 더해 9개 | organization, site, report, audit_log, finding 표 분리 |
| 프론트엔드 | React + TypeScript 화면 3개: 로그인, 점검 목록(방별), 점검 상세(자리와 추정 위치를 방 평면 그림에). 빌드한 파일은 Spring Boot가 함께 내보낸다 | | PDF 보고서, 모델 판 승인 화면, S3 + CloudFront에 따로 올리기 |
| 폰 앱 연동 | 점검 1건 올리기(같은 번호로 두 번 보내도 하나만 생김) | 최신 모델 판 정보 받기 | 20회 끊김 시험, 제조사 표 API |
| 판 배포 | | 서버는 판 등록부(버전, sha256, 조건)와 파일 내려받기만. 폰이 sha256을 확인하고 수신기 상태의 버전과 견준다. 수신기로 넘기는 것은 작은 판별 모델만 | 보정표를 옮기기 |

- 1차 범위는 2026-12 ~ 2027-02에 로컬 Docker에서 만든다. AWS 계정은 2027-03 배포 직전에 만들고, 그때 1차 범위를 올린 뒤 2차를 더한다(7절). 표의 AWS 칸은 그때 쓰는 자원이다.
- 첫 목표는 수신기 구실을 대신하는 Raspberry Pi 4B("가짜 수신기", [현재_방향.md](../../현재_방향.md) 1절), 폰 앱, 로컬 Docker 서버를 이어 점검 1건을 처음부터 끝까지 보내 보는 것이다. 앱이 할 일은 [app SPEC-003](https://github.com/DeteCam/app/blob/main/specs/003-server-sync/spec.md)에 있다.
- 1차 범위의 표 7개에서 나중에 만드는 표를 가리키는 열(org_id, site_id, model_release_id, calibration_id)은 그 표를 만들 때 더한다.
- 나중으로 미룬 것은 지운 것이 아니다. 1절부터의 전체 설계에 그대로 남겨 둔다.

**AWS 비용 (2026-12-15 확인)**

| 항목 | 값 | 출처 |
|---|---|---|
| RDS PostgreSQL db.t4g.micro, 서울 | 한 달 약 18달러, 저장 공간은 따로 | [요금 모음 사이트](https://www.bytebase.com/dbcost/rds/instance/db.t4g.micro.md) |
| EC2 t4g.small(메모리 2 GB), 서울 | 시간당 0.0208달러, 한 달 약 15달러 | [요금 모음 사이트](https://aws-pricing.com/t4g.small.html) |
| 새 계정 크레딧 | 가입할 때 100달러, 정해진 활동을 마치면 100달러까지 더 | [AWS 발표](https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan) |
| 무료 플랜 기간 | 가입 뒤 6개월 또는 크레딧을 다 쓸 때까지 | 위와 같은 AWS 발표 |
| 무료 플랜의 RDS | db.t3.micro와 db.t4g.micro에서 PostgreSQL을 쓸 수 있다 | [AWS RDS 무료 안내](https://aws.amazon.com/rds/free) |

- EC2와 RDS를 한 달 내내 켜 두면 약 33달러다(위 두 값을 더한 계산). 저장 공간과 공인 IP 주소 값이 더 붙는다. 그래서 예전 NFR-4의 "월 1만 원 미만(프리 티어)"은 지킬 수 없고, 새 계정 크레딧 안에서만 지켜진다.
- 크레딧 200달러를 모두 받으면 다섯 달쯤, 100달러만 받으면 석 달쯤 켜 둘 수 있다(어림). 시연이 없는 주에는 두 대를 멈춘다.
- 무료 플랜은 가입 뒤 6개월이면 끝난다. 그래서 AWS 계정은 배포 직전인 2027-03에 만들고, 그때까지는 노트북의 Docker에서 만든다.
- AWS는 이 혜택을 새 고객에게만 준다고 적었다. 전에 계정을 만든 적이 있으면 받지 못할 수 있다. 학과에서 수업용 크레딧을 주는지도 물어볼 만하다.
- 요금 두 줄은 AWS 공식 페이지가 아니라 요금 모음 사이트의 값이다. 정하기 전에 AWS 요금 페이지에서 다시 본다.

## 1. 무엇을, 왜

**측정은 서버 없이 한다. 서버는 측정 앞뒤를 맡는다.** 시험장 · 숙소에는 인터넷이 없을 수 있고, 측정 중에는 수신기와 폰만 무선으로 이어야 한다(R9 · NFR-8). 그래서 서버가 없어도 점검이 끝나게 만들고, 서버는 다음 네 가지를 한다.

1. **점검 기록 보관.** 점검이 끝나면 폰이 점검 요약(장소 · 방 · 측정 자리 · 판별 결과 · 추정 위치 · 신뢰도 · 사용자가 확인한 결과)을 올린다. 같은 방을 다시 점검할 때 지난 결과와 견준다.
2. **모델 · 보정표 배포.** 카메라 판별 모델(ai SPEC-001), 추정기 설정, 수신기마다의 보정표(receiver SPEC-002 "보정")를 버전으로 관리한다. 폰은 점검 전에 최신 판을 받아 두었다가 수신기에 넘긴다. 2026-12-15: 수신기로 넘기는 것은 작은 판별 모델만이다. 보정표는 수신기에서 만들고 수신기에 두며 블루투스로 옮기지 않는다. 수신기 상태가 버전과 sha256만 알린다([API 계약](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_계약.md)). 보정표 파일을 서버에 올려 보관하는 길은 정하지 않았다(확인할 것). 판 배포는 2차 범위다(0절).
3. **모델 개선 고리.** 사용자가 "여기서 카메라를 찾았다 / 카메라가 아니었다"를 확인한 결과를 라벨로 모은다. 원본 캡처가 아니라 요약 특징만 모은다. 학습은 노트북 · Colab에서 하고(AGENTS.md 4장) 새 모델을 서버에 올려 배포한다.
4. **웹 관리 화면.** 기관(시험장 · 숙박업소 점검 단체) 관리자가 점검 이력, 방별 결과, 보고서(PDF)를 본다. 점검자 계정과 수신기를 등록한다. 2026-12-15: 1차 범위는 화면 3개(로그인, 점검 목록, 점검 상세)다. 보고서는 점검 상세 화면을 브라우저에서 인쇄하는 것으로 대신하고, PDF 만들기는 나중 범위다(0절).

## 2. 구조

아래 그림과 표는 나중 범위까지 넣은 전체 설계다. 1차 · 2차에 만드는 것은 0절 표를 따른다.

```
[수신기 CM4] ──BLE── [폰 앱 (Android, ARCore)] ──HTTPS(점검 앞뒤만)── [백엔드 API (Spring Boot)] ── [PostgreSQL (AWS RDS)]
                          │ 로컬 DB(Room) + 보낼 목록                       │                              
                          │                                                  ├── [S3: 모델 · 보정표 · 보고서 PDF · 방 윤곽]
[웹 관리 화면 (React)] ──HTTPS──────────────────────────────────────────────┘    └── [FCM: 새 모델 · 보고서 알림]
```

| 부분 | 기술 | 하는 일 | 비고 |
|---|---|---|---|
| 프론트엔드 1: 폰 앱 | Android(Kotlin), ARCore, Room(SQLite), WorkManager | 수신기 조종 · AR 표시(app SPEC-001 · 002). 점검 기록을 폰에 먼저 저장하고, 인터넷이 될 때 올림 | 서버가 꺼져 있어도 점검이 끝남 |
| 프론트엔드 2: 웹 관리 화면 | React + TypeScript, S3 + CloudFront | 점검 이력 · 방별 결과 · 보고서 · 계정 · 수신기 · 모델 판 관리 | 기관 관리자용. 1차 범위는 화면 3개이고 빌드한 파일을 Spring Boot가 함께 내보낸다. S3 + CloudFront에 따로 올리기는 나중 범위 |
| 백엔드 | Spring Boot 3(Java 21), Spring Security(JWT), Spring Data JPA, OpenAPI 문서 | 인증, 점검 기록 받기 · 조회, 모델 · 보정표 배포(S3 미리 서명된 주소), 보고서 만들기 | 한 개의 서버로 시작. 1차 범위는 인증(접근 토큰만)과 점검 기록 받기 · 조회 |
| DB | PostgreSQL 16 (AWS RDS) | 기관 · 사용자 · 수신기 · 보정표 · 모델 판 · 장소 · 방 · 점검 · 자리 · 관측 기기 · 추정 · 확인 결과 | 3절. 1차 범위는 표 7개 |
| 파일 저장 | AWS S3 | 모델 파일(형식은 한 가지로 둔다. ONNX를 제안한다, ai SPEC-001 4절. 얕은 그래디언트 부스팅 모델이 ONNX로 바뀌는지는 미확인), 보정표(npz), 보고서 PDF, 방 윤곽(벽 · 바닥 면 몇 장) | 원본 CSI · 캡처는 올리지 않음. 1차 범위에서 S3에 두는 것은 방 윤곽이다(로컬 Docker에서는 폴더로 대신하고 배포할 때 S3로 바꾼다). 모델 파일은 2차부터 둔다. 보고서 PDF는 나중 범위이고, 보정표 파일을 올릴지는 정하지 않았다(2026-12-15) |
| 알림 | Firebase Cloud Messaging | 새 모델 판 승인, 보고서 완성 | 선택. 나중 범위 |
| 배포 | AWS(EC2 또는 ECS Fargate + RDS + S3 + CloudFront), GitHub Actions(빌드 · 시험 · 배포), CloudWatch | 1차 범위는 EC2 1대 + RDS 1대 + S3 버킷 1개다. 비용은 새 계정 크레딧 안에서 낸다(NFR-4. 2026-12-15에 "프리 티어 안에서 시작"을 바꿈) | 시연 뒤 자원 정리. ECS Fargate와 CloudWatch 경보는 나중 범위이고, CloudFront는 HTTPS용으로 쓸지 고른다 |

## 3. 데이터 (DB 표)

아래는 나중 범위까지 넣은 전체 설계(표 14개)다. 1차 범위는 7개(app_user, receiver, room, inspection, spot, device_obs, estimate)이고, 2차에 model_release와 calibration을 더해 9개가 된다. 나머지(organization, site, report, audit_log, finding 표 분리)는 나중 범위다(0절).

```mermaid
erDiagram
    ORGANIZATION ||--o{ APP_USER : has
    ORGANIZATION ||--o{ RECEIVER : owns
    ORGANIZATION ||--o{ SITE : has
    SITE ||--o{ ROOM : has
    RECEIVER ||--o{ CALIBRATION : has
    ROOM ||--o{ INSPECTION : has
    APP_USER ||--o{ INSPECTION : runs
    RECEIVER ||--o{ INSPECTION : used_in
    MODEL_RELEASE ||--o{ INSPECTION : used_in
    INSPECTION ||--o{ SPOT : has
    INSPECTION ||--o{ DEVICE_OBS : saw
    DEVICE_OBS ||--o| ESTIMATE : located
    ESTIMATE ||--o| FINDING : confirmed
    INSPECTION ||--o| REPORT : makes
```

| 표 | 주요 열 | 설명 |
|---|---|---|
| organization | id, name, kind(시험장 / 숙박 점검 / 기타) | 기관 |
| app_user | id, org_id, email, password_hash, role(관리자 / 점검자 / 열람자) | 계정. 1차 범위의 역할은 관리자와 점검자 |
| receiver | id, org_id, serial, hw_rev, firmware_ver | 수신기 1기 = 1행 |
| calibration | id, receiver_id, version, band(2.4 / 5 GHz), surface(유전체 / 금속), cover(덮개 있음 / 없음), channel_set, s3_key, sha256 | 수신기마다의 보정표. 대역과 덮개 유무 열을 더함(2026-12-15). 보정표 파일은 수신기에 두고, 서버에 올려 보관할지(s3_key)는 정하지 않았다 |
| model_release | id, kind(판별 / 추정기 설정), version, s3_key, sha256, metrics(json), status(초안 / 승인 / 내림) | 모델 판. 승인된 판만 폰이 받음 |
| site, room | id, org_id / site_id, name, kind(시험실 · 숙소 · 화장실 · 목욕탕 · 탈의실), dims | 장소와 방. **좌석 배치도 열은 두지 않는다**(R10) |
| inspection | id, room_id, user_id, receiver_id, model_release_id, calibration_id, started_at, ended_at, bands, status | 점검 1회 |
| spot | id, inspection_id, seq, x, y, z, yaw, kind(가구 위 / 벽 거치대), surface(유전체 / 금속) | 수신기를 둔 자리. kind와 surface 값은 앱 ↔ 수신기 계약의 "놓인 곳"과 "면"에 맞춘다(2026-12-15. 예전 kind 값은 W · F · T · B) |
| device_obs | id, inspection_id, oui, mac_hash, band, channel, pkt_rate, features(json), camera_prob, judged | 관측한 기기. **MAC 원본은 저장하지 않는다**(4절) |
| estimate | id, device_obs_id, bearing(json), x, y, z, sigma_m, zone(json), confidence, method_ver | 추정 위치 · 의심 구역. 1차 범위에서는 확인 결과(confirmed, found_xyz, note)를 이 표의 열로 둔다 |
| finding | id, estimate_id, confirmed(찾음 / 아님 / 모름), found_xyz, note | 사용자가 확인한 결과(모델 개선 라벨). 표로 나누는 것은 나중 범위 |
| report | id, inspection_id, s3_key | 보고서 PDF |
| audit_log | id, user_id, action, target, at | 누가 무엇을 봤는지 |

## 4. 개인정보 · 보안

- **올리지 않는 것:** CSI 원본, 패킷 캡처(pcap), 다른 사람 기기의 MAC 주소 원본, 영상 · 사진(사용자가 고른 증거 사진만 동의 뒤 선택). AGENTS.md 9장(남의 기기 MAC · 원본 캡처를 올리지 않음)과 같은 원칙이다.
- **MAC은 두 가지로만 남긴다:** 제조사 앞 3바이트(OUI)와 점검마다 새로 만든 소금값을 섞은 해시. 소금값은 점검이 끝나면 폰에서 지운다. 같은 점검 안에서만 같은 기기를 묶을 수 있고 나중에 되찾을 수 없다.
- HTTPS만 쓴다. 로그인은 JWT(접근 토큰 15분 · 갱신 토큰 14일). 기관 단위로 행 접근을 막는다(다른 기관의 점검을 볼 수 없음). 1차 범위는 접근 토큰만 쓰고, 점검자는 자기 점검만 본다(관리자는 모두 본다). 갱신 토큰 없이 15분 수명을 쓰면 점검을 올릴 때마다 다시 로그인해야 하므로, 1차 범위의 접근 토큰 수명은 24시간으로 둔다(시작값). 갱신 토큰을 넣을 때 15분으로 되돌린다. 갱신 토큰과 기관 단위 접근 제한은 나중 범위다(0절).
- 시험장 기록은 좌석 정보를 담지 않는다(R10). 의심 책상은 그 점검의 AR 좌표로만 남는다.
- 보관 기간: 기본 1년, 기관 관리자가 지울 수 있음. 지운 기록은 감사 기록만 남는다.

## 5. 주소(API) 계약 (서버, v1)

| 이름 | 방법 | 설명 |
|---|---|---|
| `/api/v1/auth/login`, `/auth/refresh` | POST | 로그인, 토큰 갱신 |
| `/api/v1/receivers/{serial}/calibration/latest` | GET | 그 수신기의 최신 보정표 정보 + 내려받을 주소 |
| `/api/v1/models/latest?kind=classifier` | GET | 승인된 최신 모델 정보 + 내려받을 주소 |
| `/api/v1/oui/latest` | GET | 제조사 표(카메라 제조사 목록 포함) |
| `/api/v1/inspections` | POST | 점검 만들기(폰이 만든 UUID로, 같은 요청을 두 번 보내도 하나만 생김) |
| `/api/v1/inspections/{id}` | PUT · GET | 점검 마치기 · 조회 |
| `/api/v1/inspections/{id}/spots` · `/observations` · `/estimates` | POST | 자리 · 관측 기기 · 추정을 묶어서 올림 |
| `/api/v1/estimates/{id}/finding` | POST | 사용자가 확인한 결과 |
| `/api/v1/inspections/{id}/report` | GET | 보고서 PDF |
| `/api/v1/rooms/{id}/inspections` | GET | 같은 방 점검 이력(지난 결과와 견주기) |
| `/api/v1/admin/models` · `/admin/calibrations` · `/admin/users` | POST · PATCH | 관리자: 모델 판 올리기 · 승인, 보정표 등록, 계정 |

- 범위(0절): 1차에 만드는 것은 로그인(`/auth/login`)과 점검 올리기 · 조회(`/inspections` 아래)다. 2차에 최신 모델 판 정보(`/models/latest`)를 더한다. 토큰 갱신(`/auth/refresh`), 제조사 표(`/oui/latest`), 보정표 받기(`/receivers/{serial}/calibration/latest`), 보고서 PDF(`/inspections/{id}/report`)는 나중 범위다. 나머지 이름을 어느 범위에 넣을지는 구현할 때 이 표에 적는다.
- 폰 앱은 점검 기록을 먼저 로컬 DB에 쓰고 "보낼 목록"에 넣는다. 인터넷이 되면 WorkManager가 순서대로 보낸다. 모든 요청은 같은 것을 두 번 보내도 결과가 같다.
- 응답 형식과 오류 코드는 서버 저장소의 OpenAPI 문서로 고정하고, 앱과 웹이 같은 문서에서 코드를 만든다.

## 6. 요구사항

| 번호 | 요구사항 | 수용 기준 | 확인 방법 |
|---|---|---|---|
| FR-1 | 서버 없이 점검 | 비행기 모드에서 점검을 처음부터 끝까지 마칠 수 있다 | 시연(V6) |
| FR-2 | 기록 올리기 | 인터넷이 되면 쌓인 점검이 모두 올라간다. 중간에 끊겨도 빠지거나 두 번 들어가지 않는다. 1차 범위: 같은 번호로 두 번 보내도 하나만 생긴다 | 1차: 같은 점검을 두 번 올리고 1건인지 본다. 통합 시험(연결을 끊었다 붙이기 20회)은 나중 범위(2026-12-15) |
| FR-3 | 판 배포(2차) | 승인된 판별 모델만 내려가고, 폰이 sha256을 확인한 뒤 수신기 상태의 버전과 견줘 다를 때만 수신기에 넘긴다. 수신기에 넘기는 것은 판별 모델만이다. 보정표는 수신기에 둔다(2026-12-15) | 통합 시험 |
| FR-4 | 웹 관리 화면 | 기관 관리자가 방별 점검 이력 · 결과 지도 · 보고서를 본다. 1차 범위: 화면 3개(로그인, 점검 목록, 점검 상세)이고, 보고서는 점검 상세 화면을 브라우저에서 인쇄해 대신한다(2026-12-15) | 시연 |
| FR-5 | 지난 결과 견주기 | 같은 방을 다시 점검하면 지난 의심 구역을 함께 보여 준다 | 시연 |
| NFR-1 | 개인정보 | DB · S3에 MAC 원본 · CSI · 캡처가 없다 | DB 열 · S3 객체 검사 스크립트 |
| NFR-2 | 접근 제어 | 점검자 계정으로 다른 사용자의 점검을 조회하면 403(관리자는 모두 본다). 기관 단위 제한은 나중 범위(2026-12-15. 예전 문장은 "다른 기관 계정으로 점검 조회 시 403") | API 시험 |
| NFR-3 | 성능 | 점검 1회 올리기(자리 8곳 · 기기 30대) 3초 안(4G) | 부하 시험(k6). 나중 범위(2026-12-15) |
| NFR-4 | 비용 | 시연 기간 AWS 비용은 새 계정 크레딧 안에서 낸다(자기 돈 0원 목표). 계정은 2027-03 배포 직전에 만들고, 시연이 없는 주에는 EC2와 RDS를 멈춘다. 크레딧을 넘을 것 같으면 사용자에게 먼저 알린다 | 청구서 |

- NFR-4는 2026-12-15에 고쳤다. 예전 문장 "시연 기간 AWS 비용 월 1만 원 미만(프리 티어)"은 지킬 수 없다. EC2와 RDS를 늘 켜 두면 한 달 약 33달러다(2026-12 요금 확인, 0절).

## 7. 일정 (뼈대는 요약 계획서 · 발표자료와 같음, 2026-12-15에 범위를 나눔)

| 시기 | 서버 · DB · 클라우드 |
|---|---|
| 2026-12 ~ 2027-02 (겨울방학) | 1차 범위를 로컬 Docker에서 만든다: 표 7개(JPA), 로그인 · 점검 올리기 · 조회 API, 웹 화면 3개, GitHub Actions 시험 |
| 2027-03 | AWS 계정을 만들고 배포(EC2 · RDS · S3. CloudFront는 HTTPS용으로 쓸지 고른다). 2차 범위: 모델 판 등록부와 파일 내려받기, 앱이 최신 모델 판 정보 받기 |
| 2027-04 (데모 발표) | 웹 관리 화면(점검 목록, 점검 상세의 방 평면 그림. 보고서는 브라우저 인쇄) |
| 2027-05 ~ 06 | 개인정보 검사 스크립트, 최종 시연. 부하 · 끊김 시험은 나중 범위(0절) |

## 8. 범위 밖

- 측정 중 실시간으로 CSI를 서버에 보내기(R9 · 개인정보 · 인터넷 없는 현장 때문에 하지 않음).
- 서버에서 위치를 다시 계산하기. 계산은 수신기 · 폰에서 끝낸다. 서버는 기록 · 배포 · 관리만 한다.
- 결제 · 다중 언어.
