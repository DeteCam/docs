# DeteCam

> **이 문서로 알 수 있는 것**: 무엇을 만드는지, 왜 이렇게 만드는지, 지금 어디까지 왔는지, 다음에 무엇을 읽으면 되는지.
> **상태**: 2026-12-23 기준 설계와 시뮬레이션을 마치고 부품을 기다리는 단계입니다. 실물로 잰 성능 숫자는 아직 없습니다.

DeteCam은 방에 숨겨진 Wi-Fi 카메라를 찾아 **3차원 위치를 스마트폰 AR로 보여 주는** 종합설계(졸업작품)입니다. 숙소 · 화장실 · 탈의실의 불법 촬영 카메라와 시험실의 부정행위 카메라를 찾는 데 씁니다.

| 물음 | 짧은 답 |
|---|---|
| 무엇을 만드나 | 들고 다니는 수신기 한 대와 스마트폰 앱. 목표는 카메라의 80% 이상을 3차원 0.5 m 안에서 찾기입니다 |
| 왜 이 방법인가 | 카메라가 스스로 내는 신호만 쓰고, 가까이 옮겨 다시 재서 벽 반사의 영향을 줄입니다([이유](#왜-이-설계인가)) |
| 어디까지 왔나 | 설계와 시뮬레이션을 마쳤고 부품 세 가지를 기다립니다. 실측은 아직 없습니다([상태](#지금-어디까지-왔나)) |
| 무엇부터 읽나 | 새로 왔으면 [할_일.md](할_일.md)와 [결정과 근거](design/결정과_근거.md)입니다([역할별 순서](#누가-무엇부터-읽나)) |

![수신기 겉모습(설계 그림)](https://raw.githubusercontent.com/DeteCam/receiver/main/hardware/images/수신기_외형_비스듬히.png)

## 어떻게 찾나

1. **골라내기**: 주변 기기가 주고받는 Wi-Fi 신호의 시각과 크기만 보고 카메라를 골라냅니다. 내용은 풀어 보지 않습니다.
2. **방향 재기**: 수신기가 그 카메라의 신호를 안테나 16개로 번갈아 받습니다. 안테나마다 신호가 닿는 때가 조금씩 다르므로, 그 차이로 신호가 온 방향을 계산합니다.
3. **대강의 위치**: 수신기를 벽 쪽 두 자리에 차례로 놓고 잽니다. 두 방향을 방 지도 위에서 합쳐 위치를 어림잡습니다.
4. **다가가서 다시 재기**: 앱이 추정 위치에서 0.5 ~ 1.3 m 떨어진 가구 위나 벽 거치대를 안내합니다. 그곳에서 두 번 이상 더 재어 위치를 좁힙니다. 이 절차를 근접 측정이라고 부릅니다.
5. **보여 주기**: 스마트폰 AR 화면에 방향과 의심 구역을 띄웁니다. 확정이 아니라 "의심"으로 보여 줍니다.

시험실에서는 시험 중에 다가갈 수 없습니다. 그래서 앞벽 두 자리에서 재고 의심 책상 세 곳을 표시합니다.

## 왜 이 설계인가

- **카메라는 도와주지 않습니다.** 그래서 카메라가 스스로 내보내는 신호만 듣고 방향을 재는 방식을 골랐습니다.
- **수신 단자가 두 개인 Wi-Fi 카드 한 장으로 안테나 16개를 씁니다.** 전자 스위치로 안테나를 차례로 고르고, 가운데 기준 안테나와 견주어 차이를 잽니다. 단자가 많은 비싼 장비가 필요 없습니다.
- **실내 위치 오차의 대부분은 벽에 튕긴 반사 신호에서 옵니다.** 계산에서 반사를 모두 지우면, 벽 쪽 네 자리에서 재어 0.5 m 안에 찾는 카메라가 62%에서 83%로 늘어납니다(개발용 방).
- **그래서 카메라 가까이 가서 다시 잽니다.** 가까울수록 곧장 온 신호가 반사보다 세기 때문입니다. 같은 네 번을 재도 0.5 m 안에 찾은 비율이 55.9%에서 78.9%로 올랐습니다(검증용 방 8개, 계산값). 다만 이 계산은 가까운 자리를 가구가 없는 공중에서 골랐으므로 다시 계산하고 있습니다(U23).
- **시중 부품만 꽂고 조여서 만듭니다.** 납땜도 주문 기판도 없고, 부품값은 70만 원 미만입니다.

아직 풀지 못한 것도 있습니다. 금속 칸막이 화장실과 계단식 강의실은 계산에서 목표에 못 미칩니다. 결정마다의 이유와 근거는 [design/결정과_근거.md](design/결정과_근거.md)에, 버린 대안은 [design/버린_방향.md](design/버린_방향.md)에 있습니다.

## 지금 어디까지 왔나

| 부분 | 상태 | 다음 |
|---|---|---|
| 수신기 하드웨어 | 설계 끝. 부품은 모두 샀고 세 가지가 배송 중 | 3D 출력, 부품이 오면 조립 |
| 안테나 스위치 펌웨어(Pico) | 만들었고 에뮬레이터 시험을 통과 | 실물 Pico에서 시험 |
| CSI 수집 | 공개 프로그램과 드라이버를 우리 보드에 맞게 고친 첫 판. PC 시험을 통과 | 보드가 오면 첫 관문 시험 |
| 위치 추정 | 시뮬레이션으로 방식을 고름 | 놓을 수 있는 자리만으로 다시 계산하는 중(U23) |
| 카메라 판별 | 공개 데이터로 기준선만 만듦 | 실제 기기 신호 모으기 |
| 앱 · 서버 | 명세와 통신 약속만 있음 | 가짜 수신기로 점검 한 건을 끝까지 잇기 |
| 실측 성능 | 없음 | 조립 뒤 빈 방부터 측정 |

CSI(채널 상태 정보)는 Wi-Fi 카드가 신호마다 재는 세기와 위상입니다. 방향 계산의 재료입니다.

**가장 먼저 할 세 가지**

1. 실제로 놓을 수 있는 자리(가구 윗면과 벽 거치대)만으로 근접 측정을 다시 계산합니다. 지금 계산값은 가까운 두 자리를 모두 공중에서 골랐습니다.
2. 부품이 오기 전에 할 수 있는 코드 일을 합니다. Pico 펌웨어를 실물에서 시험하고, 가짜 수신기를 만들고, CSI 소프트웨어를 측정 프로그램에 잇습니다.
3. 보드가 오면 AX210 카드가 카메라 신호에서 두 단자의 CSI를 내주는지부터 봅니다. 이것이 안 되면 나머지가 소용없습니다(첫 관문, U5).

자세한 순서와 이유는 [할_일.md](할_일.md)에 있습니다.

## 누가 무엇부터 읽나

| 읽는 사람 | 읽는 순서 |
|---|---|
| 교수님 · 심사위원 | [주제_설명서.md](주제_설명서.md), [design/설계_한눈에.md](design/설계_한눈에.md), [회로 설계](https://github.com/DeteCam/receiver/blob/main/hardware/회로_설계.md) |
| 새 팀원 | 이 문서, [할_일.md](할_일.md), [design/결정과_근거.md](design/결정과_근거.md), 맡은 저장소의 README |
| AI 에이전트 | 이 문서, [AGENTS.md](AGENTS.md), [할_일.md](할_일.md), [design/결정과_근거.md](design/결정과_근거.md), 맡은 스펙 |
| 조립하는 사람 | [구매_부품_목록.md](구매_부품_목록.md), [출력 안내](https://github.com/DeteCam/receiver/blob/main/hardware/cad/print/README.md), [조립 순서](https://github.com/DeteCam/receiver/blob/main/hardware/조립_순서.md), [처음 켜기와 점검](https://github.com/DeteCam/receiver/blob/main/hardware/처음_켜기와_점검.md) |
| 앱 · 서버 개발자 | [app README](https://github.com/DeteCam/app/blob/main/README.md), [앱과 수신기의 API 계약](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_계약.md), [서버 스펙](specs/001-server-cloud/spec.md) |
| AI · 위치 추정 개발자 | [ai README](https://github.com/DeteCam/ai/blob/main/README.md), [알고리즘 설계](https://github.com/DeteCam/ai/blob/main/docs/알고리즘_설계.md), [위치 추정 계산 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_위치_추정.md) |

모르는 낱말은 [design/용어집.md](design/용어집.md)에서 찾습니다.

## 저장소 지도

| 저장소 | 담는 것 |
|---|---|
| docs (여기) | 목표와 규칙, 설계의 이유, 위험, 할 일, 부품 목록, 조사 |
| [receiver](https://github.com/DeteCam/receiver) | 수신기 스펙, 회로 · 배선 · 조립, 3D 출력 파일, 펌웨어, CSI 소프트웨어, 시뮬레이션 |
| [ai](https://github.com/DeteCam/ai) | 카메라 판별, 방향 · 위치 추정 |
| [app](https://github.com/DeteCam/app) | 스마트폰 앱, 앱과 수신기의 API 계약 |
| [receiver-legacy](https://github.com/DeteCam/receiver-legacy) | 예전 돌판 수신기. 비교 기준으로만 쓰고 고치지 않습니다 |
| [papers](https://github.com/DeteCam/papers) (비공개) | 참고 논문 원문 |
| [.github](https://github.com/DeteCam/.github) | 조직 첫 화면, 커밋 · PR 규칙과 양식 |

## 이 사실은 어느 문서에 있나

같은 사실은 한 곳에만 자세히 적고, 다른 문서는 그곳을 가리킵니다. 고칠 때도 이 표의 문서를 고칩니다.

| 사실 | 문서 |
|---|---|
| 목표 G1 ~ G4, 요구사항 R1 ~ R11, 일하는 규칙 | [AGENTS.md](AGENTS.md) |
| 지금 상황, 다음 할 일, 일정 | [할_일.md](할_일.md) |
| 지금 설계의 모습과 동작 | [design/설계_한눈에.md](design/설계_한눈에.md) |
| 결정한 이유와 근거(D 번호) | [design/결정과_근거.md](design/결정과_근거.md) |
| 버린 대안과 다시 볼 조건 | [design/버린_방향.md](design/버린_방향.md) |
| 위험과 아직 확인하지 않은 것(U 번호) | [design/위험과_확인할_것.md](design/위험과_확인할_것.md) |
| 낱말 풀이 | [design/용어집.md](design/용어집.md) |
| 부품, 가격, 구매 상태 | [구매_부품_목록.md](구매_부품_목록.md) |
| 부품의 실제 치수와 출처 | [research/부품_치수와_무게.md](research/부품_치수와_무게.md) |
| CSI와 위상에 대한 논문 근거 | [research/CSI_수집_근거.md](research/CSI_수집_근거.md) |
| 카메라 판별과 위치 추정 선행 연구 | [research/카메라_판별과_위치_추정_조사.md](research/카메라_판별과_위치_추정_조사.md) |
| 외부 검토에 대한 판정 | [research/외부_검토_판정.md](research/외부_검토_판정.md) |
| 시스템 전체 스펙, 서버 스펙 | [specs/000-system/spec.md](specs/000-system/spec.md), [specs/001-server-cloud/spec.md](specs/001-server-cloud/spec.md) |
| 수신기 요구사항과 벤치 계획 | [receiver 스펙](https://github.com/DeteCam/receiver/blob/main/specs/002-switch-ring-receiver/spec.md) |
| 회로, 배선, 조립, 켜기 | receiver의 [`hardware/`](https://github.com/DeteCam/receiver/tree/main/hardware) |
| 출력할 판, 색, 순서 | [출력 안내](https://github.com/DeteCam/receiver/blob/main/hardware/cad/print/README.md) |
| 시뮬레이션 숫자와 조건 | receiver의 [위치 추정 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_위치_추정.md), [머리 덮개 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_머리_덮개.md) |
| 학교에 낸 요약 계획서 | [capstone_plan/](capstone_plan/) |
