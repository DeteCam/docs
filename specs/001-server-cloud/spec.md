# SPEC-001: 서버 · DB · 클라우드

> **이 문서로 알 수 있는 것**: 서버가 왜 있고 무엇을 맡는지, 어떤 기술로 언제까지 무엇을 만드는지.
> **상태**: 2026-12-24 기준 1차 기능을 만들어 [server](https://github.com/DeteCam/server) 저장소에 올렸다. 앱과는 아직 잇지 않았고, 2차는 시작하지 않았다.

만드는 구조와 순서는 [plan.md](plan.md)에, 할 일은 [tasks.md](tasks.md)에 있다. 기준은 [AGENTS.md](../../AGENTS.md)와 [시스템 스펙](../000-system/spec.md)이다. 앱이 서버와 주고받는 일은 [앱 SPEC-003](https://github.com/DeteCam/app/blob/main/specs/003-server-sync/spec.md)에 있다. 저장하는 값은 앱이 수신기에서 받은 그대로다. 그래서 열 이름과 단위는 [앱 ↔ 수신기 API 필드](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_필드.md)(초안)와 글자까지 같다. 아래에서 "계약"은 이 필드 문서와 [API 계약](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_계약.md)을 함께 이르는 말이다.

## 1. 한눈에 보기

**측정은 서버 없이 끝난다. 서버는 점검 앞뒤를 맡는다.** 숙소나 시험장에는 인터넷이 없을 수 있다. 그래서 점검에는 수신기와 폰만 있으면 된다(R9, NFR-8). 서버가 하는 일은 네 가지다.

1. **점검 기록 보관**: 점검이 끝나면 폰이 요약을 올린다. 같은 방을 다시 점검할 때 지난 결과와 견준다.
2. **판별 모델 배포**: 새 카메라 판별 모델을 버전으로 관리하고 폰을 거쳐 수신기에 넘긴다.
3. **모델 개선**: 사용자가 "카메라가 맞았다 / 아니었다"를 확인한 결과를 학습용 정답으로 모은다.
4. **관리 화면**: 관리자가 웹에서 점검 이력과 결과를 본다.

### 왜 서버까지 만드나

- 점검 기록이 폰 한 대에만 있으면 관리자가 볼 수 없다. 폰을 잃어버리면 기록도 사라진다.
- 판별 모델은 실제 기기 자료가 늘 때마다 바뀐다. 수신기마다 파일을 손으로 옮기면 어떤 버전으로 잰 결과인지 알 수 없다.
- 종합설계 과목은 프론트엔드 · 백엔드 · DB · 클라우드를 모두 갖추도록 요구한다. 앱만 만드는 주제는 받지 않고, 앱은 서버와 연동해야 한다(2026-2 설명회).

## 2. 구조와 기술

```
[수신기 CM4] ──블루투스── [폰 앱] ──HTTPS(점검 앞뒤만)── [백엔드 Spring Boot] ── [DB PostgreSQL]
                            │                                    │
                     폰 안의 DB와 보낼 목록                      └── [파일 저장소 S3]
[웹 관리 화면 React] ──HTTPS──────────────────────────────────── (백엔드로)
```

기술은 학교에 낸 계획서에 적은 그대로 쓴다. 계획서에 버전은 없다. Spring Boot는 4를 쓴다. 3의 무료 보안 수정은 [2026-06-25의 3.5.16](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/)으로 끝났다.

| 부분 | 기술 | 맡는 일 | 필요한 이유 |
|---|---|---|---|
| 폰 앱 | Kotlin, ARCore, Room, WorkManager | 측정 조종, AR 표시, 기록 올리기 | 기록을 폰에 먼저 저장해 인터넷이 없어도 점검이 끝난다 |
| 웹 관리 화면 | React + TypeScript | 점검 이력과 결과 보기 | 앱을 깔지 않은 관리자도 큰 화면으로 본다 |
| 백엔드 | Spring Boot 4(Java 21) | 로그인, 기록 받기와 조회, 모델 배포 | 로그인 · DB 연결 · API 문서를 한 틀에서 만든다 |
| DB | PostgreSQL 16(AWS RDS) | 방 · 점검 · 자리 · 추정 저장 | 방, 점검, 자리가 서로 이어진 자료라 관계형이 맞는다 |
| 파일 저장소 | AWS S3 | 방 윤곽과 모델 파일 저장 | 큰 파일을 DB에 넣지 않는다 |
| 서버 컴퓨터 | AWS EC2 1대 | Docker로 백엔드 실행 | 폰과 웹이 어디서나 접속한다. 한 대로 시작해 비용과 관리할 것을 줄인다 |

- 백엔드는 Spring Security(JWT 로그인)와 Spring Data JPA를 쓴다. API 문서는 OpenAPI로 만들고, 앱과 웹이 같은 문서에서 코드를 만든다.
- 웹 화면을 빌드한 파일은 처음에는 Spring Boot가 함께 내보낸다. 따로 배포할 것을 하나 줄이기 위해서다.
- 모델 파일의 형식은 결정 트리를 그대로 적은 JSON 하나다. 정한 이유는 [ai SPEC-001](https://github.com/DeteCam/ai/blob/main/specs/001-camera-classifier/spec.md) 4절에 있다. 서버는 파일의 내용을 읽지 않고 크기(512 kB까지)와 sha256만 본다.
- 학습은 서버가 아니라 노트북과 Colab에서 한다. 서버에는 학습이 끝난 모델만 올린다.

## 3. 만드는 순서

전체 설계를 한꺼번에 만들지 않는다. 1차만으로도 AWS · DB · 백엔드 · 프론트엔드가 모두 보인다. "나중"은 지운 것이 아니라 미룬 것이다.

| 구분 | 1차(2026-12 ~ 2027-02, 로컬 Docker) | 2차(2027-03, AWS 배포 때) | 나중 |
|---|---|---|---|
| AWS | 배포 때 쓸 자원: EC2 1대, RDS 1대, S3 버킷 1개 | 1차 결과를 올린다 | ECS Fargate, FCM 알림, CloudWatch 경보 |
| 파일 | 방 윤곽을 서버 컴퓨터의 폴더에 둔다 | 방 윤곽과 모델 파일을 S3에 둔다 | |
| 백엔드 | 로그인, 점검 올리기와 조회 | 모델 등록부와 파일 내려받기 | 갱신 토큰, 열람자 역할, 기관 단위 접근 제한 |
| DB | 표 7개 | `model_release`, `calibration`을 더해 9개 | 표 5개를 더해 14개 |
| 웹 | 로그인, 점검 목록, 점검 상세 | | PDF 보고서, 모델 승인 화면, 따로 배포 |
| 앱 연동 | 점검 1건 올리기 | 최신 모델 정보 받기 | 20회 끊김 시험, 제조사 표 받기 |

- **첫 목표**는 점검 1건을 끝까지 보내 보는 것이다. Raspberry Pi 4B에서 돌리는 가짜 수신기, 폰 앱, 로컬 Docker 서버를 잇는다.
- **점검 상세 화면**은 측정 자리와 추정 위치를 방 평면 그림에 그린다. 보고서는 이 화면을 브라우저에서 인쇄해 대신한다.
- **CloudFront**를 HTTPS용으로 쓸지는 배포할 때 고른다. 백엔드 부하 시험(k6)은 나중 범위다.
- **수신기로 넘기는 것은 판별 모델뿐이다.** 안테나 보정표는 수신기에서 만들고 수신기에 둔다. 수신기는 상태에 가진 보정표의 목록(대역, 채널, 놓는 면, 버전, sha256)만 알린다. 보정표 사본을 서버에 보관할지는 정하지 않았다.

### 일정

| 시기 | 할 일 |
|---|---|
| 2026-12 ~ 2027-02 | 1차 범위를 로컬 Docker에서 만든다. GitHub Actions로 시험을 돌린다 |
| 2027-03 | AWS 계정을 만들고 배포한다. 2차 범위를 더한다 |
| 2027-04 데모 발표 | 웹의 점검 목록과 점검 상세를 보인다 |
| 2027-05 ~ 06 | 개인정보 검사 스크립트를 돌리고 최종 시연을 한다 |

## 4. AWS 비용

EC2와 RDS를 한 달 내내 켜 두면 **약 33달러**다. 저장 공간과 공인 IP 주소 값은 따로 붙는다. 그래서 새 계정에 주는 크레딧 안에서만 쓰고, 시연이 없는 주에는 두 대를 멈춘다.

| 항목 | 값 | 출처 |
|---|---|---|
| RDS PostgreSQL db.t4g.micro, 서울 | 한 달 약 18달러 | [요금 모음 사이트](https://www.bytebase.com/dbcost/rds/instance/db.t4g.micro.md) |
| EC2 t4g.small(메모리 2 GB), 서울 | 시간당 0.0208달러, 한 달 약 15달러 | [요금 모음 사이트](https://aws-pricing.com/t4g.small.html) |
| 새 계정 크레딧 | 가입 때 100달러, 정해진 활동을 마치면 100달러 더 | [AWS 발표](https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan) |
| 무료 플랜 기간 | 가입 뒤 6개월, 또는 크레딧을 다 쓸 때까지 | 위와 같은 AWS 발표 |
| 무료 플랜의 RDS | db.t4g.micro에서 PostgreSQL을 쓸 수 있다 | [AWS RDS 무료 안내](https://aws.amazon.com/rds/free) |

- 크레딧 200달러를 모두 받으면 다섯 달쯤, 100달러만 받으면 석 달쯤 켜 둘 수 있다(추정).
- 무료 플랜은 6개월이면 끝난다. 그래서 계정은 배포 직전인 2027-03에 만든다.
- 이 혜택은 새 고객에게만 준다. 전에 AWS 계정을 만든 적이 있으면 받지 못할 수 있다. 학과에서 수업용 크레딧을 주는지도 물어본다.
- 요금 두 줄은 공식 페이지가 아니라 요금 모음 사이트의 값이다(2026-12-15 확인). 배포 전에 AWS 요금 페이지에서 다시 본다.

## 5. 요구사항

| 번호 | 요구사항 | 합격 기준 | 확인 방법 |
|---|---|---|---|
| FR-1 | 서버 없이 점검 | 비행기 모드에서 점검을 처음부터 끝까지 마친다 | 시연(V6) |
| FR-2 | 기록 올리기 | 인터넷이 되면 쌓인 점검이 모두 올라간다. 중간에 끊겨도 빠지거나 두 번 들어가지 않는다 | 같은 점검을 두 번 올려 1건인지 본다 |
| FR-3 | 모델 배포(2차) | 승인된 판별 모델만 내려간다. 폰이 sha256을 확인하고, 수신기의 버전과 다를 때만 넘긴다 | 통합 시험 |
| FR-4 | 웹 관리 화면 | 관리자가 방별 점검 이력, 결과 지도, 보고서를 본다 | 시연 |
| FR-5 | 지난 결과 견주기 | 같은 방을 다시 점검하면, 볼 수 있는 지난 점검의 의심 구역을 함께 보여 준다 | 시연 |
| NFR-1 | 개인정보 | DB와 S3에 MAC 주소 원본, CSI, 캡처가 없다 | DB 열과 S3 파일 검사 스크립트 |
| NFR-2 | 접근 제어 | 점검자가 다른 사용자의 점검을 조회하면 403을 돌려준다. 관리자는 모두 본다 | API 시험 |
| NFR-3 | 성능(나중) | 점검 1회 올리기(자리 8곳, 기기 30대)가 4G에서 3초 안 | 부하 시험(k6) |
| NFR-4 | 비용 | 시연 기간 AWS 비용을 새 계정 크레딧 안에서 낸다. 자기 돈 0원이 목표다 | 청구서 |

- **FR-2**의 1차 기준은 "같은 번호로 두 번 보내도 하나만 생긴다"이다. 연결을 20회 끊었다 붙이는 시험은 나중에 한다.
- **FR-4**의 1차 범위는 화면 3개(로그인, 점검 목록, 점검 상세)다.
- **FR-5**에서 볼 수 있는 점검은 NFR-2가 정한다. 점검자는 자기가 한 점검, 관리자는 모든 점검이다. 두 점검의 AR 좌표를 맞추는 방법은 아직 없다([앱 SPEC-003](https://github.com/DeteCam/app/blob/main/specs/003-server-sync/spec.md) 4절).
- **NFR-2**의 기관 단위 접근 제한은 나중에 더한다.
- **NFR-4**에서 크레딧을 넘을 것 같으면 사용자에게 먼저 알린다.

## 6. 데이터(DB 표)

아래는 나중 범위까지 넣은 전체 설계다. 나중에 만드는 표를 가리키는 열은 그 표를 만들 때 더한다.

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

| 표 | 범위 | 담는 것 | 주요 열 |
|---|---|---|---|
| `app_user` | 1차 | 계정 | id, org_id, email, password_hash, role(관리자 / 점검자 / 열람자) |
| `receiver` | 1차 | 수신기 1기 | id, org_id, serial, hw_rev, firmware(json) |
| `room` | 1차 | 방 | id, site_id, name, space, size |
| `inspection` | 1차 | 점검 1회 | 아래 목록 |
| `spot` | 1차 | 수신기를 둔 자리 | 아래 목록 |
| `device_obs` | 1차 | 관측한 기기 | 아래 목록 |
| `estimate` | 1차 | 추정 위치와 의심 구역 | 아래 목록 |
| `model_release` | 2차 | 판별 모델과 추정기 설정의 버전 | id, kind, version, s3_key, sha256, metrics, status(초안 / 승인 / 내림) |
| `calibration` | 2차 | 수신기 보정표의 정보 | 아래 목록 |
| `organization` | 나중 | 기관 | id, name, kind(시험장 / 숙박 점검 / 기타) |
| `site` | 나중 | 장소 | id, org_id, name, kind |
| `finding` | 나중 | 사용자가 확인한 결과 | id, estimate_id, confirmed(찾음 / 아님 / 모름), found_xyz, note |
| `report` | 나중 | 보고서 PDF | id, inspection_id, s3_key |
| `audit_log` | 나중 | 누가 무엇을 봤는지 | id, user_id, action, target, at |

열이 많은 표는 다음과 같다. `(json)`은 묶음 그대로 넣는 열이다.

```
inspection   id, room_id, user_id, receiver_id, model(json), calibration(json), outline_s3_key,
             started_at, ended_at, bands, status
spot         id, inspection_id, seq, x, y, z, yaw, pitch, roll, pose_error(json), kind, surface
device_obs   id, inspection_id, device_id, band, channel, oui, mac_hash, pps, features(json),
             camera_prob, judged, reasons(json), csi_available, measurements(json)
estimate     id, device_obs_id, x, y, z, azimuth, elevation, from_spot, zone(json), map_spread_m,
             confidence, suspect_desks(json), method_ver
calibration  id, receiver_id, version, band, surface, cover(덮개 있음 / 없음), channels(json), s3_key, sha256
```

**열마다 어디서 오나.** 수신기의 답이 계약의 이름 그대로 들어온다. 길이는 m, 각도는 도(°)다.

| 열 | 어디서 오나 |
|---|---|
| `receiver`의 serial, firmware | `GET /status`의 같은 이름. firmware에는 `daemon`과 `pico`의 버전이 있다 |
| `receiver`의 hw_rev | 관리자가 적는다 |
| `room`의 name | 사용자가 앱에서 적는다 |
| `room`의 space, size | `PUT /room`의 같은 이름. space는 `exam`, `lodging`, `toilet`, `changing`, `bath` 다섯 가지다 |
| `inspection`의 id, started_at | `POST /inspection`의 `inspection_id`, `phone_time_ms` |
| `inspection`의 ended_at, status | 앱이 점검을 마칠 때 보낸다. status는 `open`(진행 중), `done`(마침), `aborted`(그만둠)다 |
| `inspection`의 bands | 잰 기기의 `band`를 모은 것 |
| `inspection`의 model, calibration | `GET /status`의 같은 이름. 어느 판으로 쟀는지 남긴다. calibration은 목록이다 |
| `inspection`의 outline_s3_key | `PUT /room`의 `planes`, `furniture_tops`, `wall_spots`, `obstacles`를 담은 파일의 이름. 책상 후보 `desks`는 넣지 않는다(R10) |
| `spot`의 seq부터 surface까지 | `POST /spots`의 같은 이름. `/calibrate`를 했으면 yaw는 그 답의 값이다 |
| `device_obs`의 device_id부터 csi_available까지 | `GET /devices`의 같은 이름 |
| `device_obs`의 measurements | 자리마다 잰 결과의 목록. `GET /measure/{id}`의 답에서 `eta_s`만 뺀다 |
| `estimate`의 x부터 method_ver까지 | `GET /result`의 같은 이름. suspect_desks는 순위대로 여덟 곳까지다 |
| `calibration`의 version, band, surface, channels, sha256 | `GET /status`의 `calibration` 목록(2차) |

- 시각은 모두 1970년부터의 밀리초로 받는다. ended_at은 started_at보다 앞설 수 없다.
- 신뢰도 `confidence`는 `high`와 `low` 두 값이고, 추정기가 정한다. `method_ver`는 위치를 계산한 추정기의 버전이다. 둘 다 서버가 만들지 않는다.
- measurements에는 실패한 측정도 넣는다. 실패를 빼고 성능을 적지 않기 위해서다.
- outline_s3_key의 파일은 1차에는 서버 컴퓨터의 폴더에, 2차부터 S3에 둔다. 열에는 두 경우 모두 파일 이름을 적는다.
- 방 윤곽을 점검마다 두는 이유는 좌표다. AR 좌표의 원점이 점검마다 달라, 자리와 의심 구역은 그 점검의 윤곽 위에만 그릴 수 있다.
- 2차에서 `model_release` 표를 만들면 `inspection`에 `model_release_id`를 더해 잇는다.
- 안내에만 쓰는 값(`advice`, `/next`의 답)과 수신기의 상태 값은 저장하지 않는다.

값과 규칙은 다음과 같다.

- 1차에서는 확인 결과(confirmed, found_xyz, note)를 `estimate`의 열로 둔다. `finding` 표로 나누는 것은 나중이다.
- 1차의 역할은 관리자와 점검자 둘이다.
- `room`에 **좌석 배치도 열을 두지 않는다**(R10).

## 7. 개인정보 · 보안

- **올리지 않는 것**: CSI 원본, 패킷 캡처, 다른 사람 기기의 MAC 주소 원본, 영상과 사진. 사용자가 고른 증거 사진만 동의를 받고 올릴 수 있다.
- **MAC 주소**는 두 가지만 남긴다. 제조사를 뜻하는 앞 3바이트 `oui`와, 점검마다 새로 만든 임의의 값(소금값)을 섞은 해시 `mac_hash`다. 해시는 수신기가 만들고, 소금값은 점검이 끝나면 수신기에서 지운다. MAC 원본과 소금값은 폰에도 서버에도 오지 않는다. 그래서 같은 점검 안에서만 같은 기기를 묶을 수 있다.
- **통신**은 HTTPS만 쓴다. 로그인은 JWT 접근 토큰으로 한다. 1차의 로컬 서버에는 아직 HTTPS가 없으므로 인터넷에 열지 않는다.
- **접속 범위**는 처음에 서버를 켠 컴퓨터 하나(127.0.0.1)다. 예시 비밀번호가 저장소에 공개되어 있기 때문이다. 폰에서 붙으려면 주소를 열고 비밀값을 새로 만든다. 예시 값을 그대로 두고 열면 서버가 켜지지 않는다. 바꾸는 법은 [server README](https://github.com/DeteCam/server/blob/main/README.md) 1절에 있다.
- **로그인 시도**는 같은 계정과 접속 주소에서 5분에 10번까지 받는다. 맞으면 처음부터 다시 센다. 넘으면 비밀번호가 맞아도 5분이 지날 때까지 거절한다. 비밀번호를 끝없이 넣어 보지 못하게 하려는 것이다.
- **토큰 수명**은 1차에서 24시간으로 둔다(시작값). 15분으로 두면 점검을 올릴 때마다 다시 로그인해야 하기 때문이다. 갱신 토큰(14일)을 넣을 때 접근 토큰을 15분으로 줄인다.
- **시험장 기록**에는 좌석 정보가 없다(R10). 의심 책상은 그 점검의 AR 좌표로만 남는다.
- **보관 기간**은 기본 1년이다. 기관 관리자가 먼저 지울 수 있고, 지운 사실은 감사 기록에 남는다.

## 8. 주소(API) 계약

주소 앞에는 모두 `/api/v1`이 붙는다.

| 주소 | 방법 | 하는 일 | 범위 |
|---|---|---|---|
| `/auth/login` | POST | 로그인 | 1차 |
| `/rooms` | POST · GET | 방 만들기, 방 목록 | 1차 |
| `/inspections` | POST · GET | 점검 만들기, 점검 목록. `room_id`를 붙이면 그 방의 이력만 준다 | 1차 |
| `/inspections/{id}` | PUT · GET | 점검 마치기, 조회 | 1차 |
| `/inspections/{id}/outline` | PUT · GET | 방 윤곽 파일 올리기와 받기 | 1차 |
| `/inspections/{id}/spots` · `/observations` · `/estimates` | POST | 자리, 관측 기기, 추정을 묶어서 올리기 | 1차 |
| `/models/latest?kind=classifier` | GET | 승인된 최신 모델 정보와 내려받을 주소 | 2차 |
| `/auth/refresh` | POST | 토큰 갱신 | 나중 |
| `/oui/latest` | GET | 제조사 표(카메라 제조사 목록 포함) | 나중 |
| `/receivers/{serial}/calibration/latest` | GET | 그 수신기의 최신 보정표 정보와 내려받을 주소 | 나중 |
| `/inspections/{id}/report` | GET | 보고서 PDF | 나중 |
| `/estimates/{id}/finding` | POST | 사용자가 확인한 결과 | 구현할 때 정함 |
| `/admin/models` · `/admin/calibrations` · `/admin/users` | POST · PATCH | 모델 올리기와 승인, 보정표 등록, 계정 관리 | 구현할 때 정함 |

- **앱이 올리는 차례**: 방을 고르거나 만들고(`/rooms`), 점검을 만들고, 방 윤곽과 자리 · 관측 기기 · 추정을 올린 뒤 점검을 마친다.
- **빼고 보낼 것**: 수신기의 답에서 `eta_s`(측정), `advice`(추정), `desks`(방)는 뺀다. 서버는 모르는 필드가 하나라도 있으면 거절한다. MAC 원본이나 좌석 정보가 실수로 들어오지 않게 하려는 것이다.
- 점검 번호는 폰이 만든 UUID다. 수신기에 보낸 `inspection_id`와 같다. 같은 요청을 두 번 보내도 결과가 같다.
- **방에는 폰이 만든 번호가 없다.** 그래서 이름, 공간, 크기가 모두 같으면 같은 방으로 본다. 폰으로 잰 크기는 잴 때마다 조금 다르다. 다시 점검하는 방은 앱이 `GET /rooms`의 목록에서 고르게 해야 이력이 한 방에 모인다.
- 점검 목록은 부르는 사람이 볼 수 있는 점검만 준다(NFR-2). 방 목록은 아직 로그인한 모두에게 모든 방을 준다. 이것을 줄이는 일은 [tasks.md](tasks.md) 2절에 있다.
- 점검 하나 안에서 기기는 `device_id`로, 자리는 `seq`로 가리킨다. 폰은 서버의 id를 몰라도 추정을 올릴 수 있다.
- 폰은 기록을 먼저 폰 안의 DB에 쓰고 "보낼 목록"에 넣는다. 인터넷이 되면 WorkManager가 순서대로 보낸다.
- 요청과 답의 꼴은 서버 저장소의 OpenAPI 문서 [`openapi.json`](https://github.com/DeteCam/server/blob/main/openapi.json)으로 고정한다. 서버가 실제로 받는 것과 다르면 자동 시험이 깨진다.

**거절하는 때.** 오류는 수신기와 같은 꼴 `{"error": "...", "message": "..."}`로 답한다. `message`에는 어느 필드가 왜 틀렸는지 적는다. 받은 앱이 할 일은 [앱 SPEC-003](https://github.com/DeteCam/app/blob/main/specs/003-server-sync/spec.md) FR-5에 있다.

| 상태 | `error` | 언제 |
|---|---|---|
| 400 | `bad_request` | 모르는 필드, 빠진 값, 종류가 다른 값이 있다. 먼저 올릴 자리나 기기를 올리지 않았다 |
| 401 | `unauthorized` | 토큰이 없거나 끝났다. 로그인이면 메일이나 비밀번호가 틀렸다 |
| 403 | `forbidden` | 다른 사람의 점검이다 |
| 404 | `not_found` | 그런 점검이 없다. 또는 방 윤곽을 올리지 않은 점검이다 |
| 413 | `too_large` | 요청 하나가 2 MB를 넘었다 |
| 429 | `too_many_requests` | 로그인 시도가 5분에 10번을 넘었다 |

## 9. 범위 밖

- 측정 중에 CSI를 서버로 실시간 전송하기. 인터넷이 없는 현장이 있고 개인정보 문제도 있다.
- 서버에서 위치를 다시 계산하기. 위치 계산은 수신기에서 끝낸다.
- 결제와 여러 언어 지원.
