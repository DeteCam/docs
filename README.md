# DeteCam

> **이 문서로 알 수 있는 것**: 무엇을 만드는지, 왜 이렇게 만드는지, 지금 어디까지 왔는지, 다음에 무엇을 읽으면 되는지.
> **상태**: 2026-12-26 기준 설계와 시뮬레이션을 마쳤고 부품도 왔습니다. 무선 카드의 첫 시험은 1 m 안쪽에서 합격했습니다. 처음 뽑은 3D 출력 부품 일부가 서로 맞지 않아 고쳤고, 고친 판을 다시 뽑을 차례입니다. 방향과 위치를 실물로 잰 숫자는 아직 없습니다.

DeteCam은 방에 숨겨진 Wi-Fi 카메라를 찾아 **3차원 위치를 스마트폰 AR로 보여 주는** 종합설계(졸업작품)입니다. 숙소 · 화장실 · 탈의실의 불법 촬영 카메라와 시험실의 부정행위 카메라를 찾는 데 씁니다.

| 물음 | 짧은 답 |
|---|---|
| 무엇을 만드나 | 들고 다니는 수신기 한 대와 스마트폰 앱. 목표는 공간 종류마다 카메라의 80% 이상을 3차원 0.5 m 안에서 찾기입니다 |
| 왜 이 방법인가 | 카메라가 스스로 내는 신호만 쓰고, 가까이 옮겨 다시 재서 벽 반사의 영향을 줄입니다([이유](#왜-이-설계인가)) |
| 어디까지 왔나 | 설계와 시뮬레이션을 마쳤고 부품도 왔습니다. 방향과 위치는 아직 실물로 재지 않았습니다([상태](#지금-어디까지-왔나)) |
| 무엇부터 읽나 | 새로 왔으면 [AGENTS.md](AGENTS.md), [할_일.md](할_일.md), [결정과 근거](design/결정과_근거.md)입니다([역할별 순서](#누가-무엇부터-읽나)) |

![수신기 겉모습(설계 그림)](https://raw.githubusercontent.com/DeteCam/receiver/main/hardware/images/수신기_외형_비스듬히.png)

## 어떻게 찾나

1. **골라내기**: 주변 기기가 주고받는 Wi-Fi 신호의 시각과 크기만 보고 카메라를 골라냅니다. 내용은 풀어 보지 않습니다.
2. **방향 재기**: 수신기가 그 카메라의 신호를 안테나 16개로 번갈아 받습니다. 안테나마다 신호가 닿는 때가 조금씩 다르므로, 그 차이로 신호가 온 방향을 계산합니다.
3. **대강의 위치**: 수신기를 벽 쪽 두 자리에 차례로 놓고 잽니다. 두 방향을 방 지도 위에서 합쳐 대강의 위치를 추정합니다.
4. **다가가서 다시 재기**: 앱이 추정 위치에서 0.5 ~ 1.3 m 떨어진 가구 위나 벽 거치대를 안내합니다. 그곳에서 두 번 이상 더 재어 위치를 좁힙니다. 이 절차를 근접 측정이라고 부릅니다.
5. **보여 주기**: 스마트폰 AR 화면에 방향과 의심 구역을 띄웁니다. 확정이 아니라 "의심"으로 보여 줍니다.

시험실에서는 시험 중에 다가갈 수 없습니다. 그래서 앞벽 두 자리에서 재고, 의심 책상을 순위대로 보여 줍니다. 감독관은 위에서부터 보며 빈 책상을 건너뜁니다.

## 왜 이 설계인가

- **카메라는 도와주지 않습니다.** 그래서 카메라가 스스로 내보내는 신호만 듣고 방향을 재는 방식을 골랐습니다.
- **수신 단자가 두 개인 Wi-Fi 카드 한 장으로 안테나 16개를 씁니다.** 전자 스위치로 안테나를 차례로 고르고, 가운데 기준 안테나와 견주어 차이를 잽니다. 단자가 많은 비싼 장비가 필요 없습니다.
- **실내 위치 오차의 가장 큰 원인은 벽에 튕긴 반사 신호입니다.** 계산에서 반사를 모두 지우면 0.5 m 안에 찾는 카메라가 62%에서 83%로 늘어납니다. 개발용 방 4개에서 벽 쪽 네 자리에 놓고 계산한 값이고, 지금 머리를 고르기 전의 안테나 배치입니다(설계 조건).
- **그래서 카메라 가까이 가서 다시 잽니다.** 가까울수록 곧장 온 신호가 반사보다 세기 때문입니다. 두 번을 추정 위치 가까이로 옮겨 재면 카메라의 81.6%를 0.5 m 안에 찾고, 추정이 안정될 때까지 재면 85.4%를 찾습니다(설계 조건). 오차를 더 크게 잡은 현실 조건에서는 76.5%와 82.0%입니다. 벽 쪽 네 자리에서만 재면 64.0%와 56.9%였습니다(실물 카드에 맞추기 전의 계산).
- **시중 부품만 꽂고 조여서 만듭니다.** 납땜도 주문 기판도 없습니다. 부품값의 한도는 70만 원 미만인데, 벽 흡착판까지 산 지금 합계는 약 70만 7천 원으로 조금 넘습니다. 모르는 배송비 한 건은 빠져 있습니다.

위 비율은 모두 **시뮬레이션 계산값**이며 목표를 이룬 증거가 아닙니다. 설계 조건은 하드웨어 오차를 설계값만큼 넣은 계산이고, 현실 조건은 오차와 잡음을 더 크게 잡은 계산입니다. 가까이 가서 다시 잰 값은 2.4 GHz, 검증용 방 8개, 카메라 960대, 사람 없는 방에서 계산했습니다. 수신기는 실제로 놓을 수 있는 가구 윗면과 벽 거치대에만 두었습니다. 자세한 표는 [놓을 수 있는 자리 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_놓을_수_있는_자리.md)에 있습니다.

아직 풀지 못한 것도 있습니다.

- **금속 칸막이 화장실**은 추정이 안정될 때까지 재도 67.9%로 목표 80%에 못 미칩니다(설계 조건). 현실 조건에서는 64.6%입니다.
- **계단식 강의실**도 목표에 못 미칩니다. 진짜 책상이 의심 책상 3곳 안에 든 비율이 72.5%입니다(현실 조건, 사람이 앉은 책상만 셈, 실물 카드에 맞추기 전의 계산).

결정마다의 이유와 근거는 [design/결정과_근거.md](design/결정과_근거.md)에, 버린 대안은 [design/버린_방향.md](design/버린_방향.md)에 있습니다.

## 지금 어디까지 왔나

| 부분 | 상태 | 다음 |
|---|---|---|
| 수신기 하드웨어 | 설계 끝. 처음 뽑은 고리 판과 다리가 맞지 않아 일곱 판을 고침. 스프링, 베어링, 나사 같은 몇 가지를 사야 하고 나머지 부품은 있음 | 고친 판 출력, 부품 시험, 조립 |
| 안테나 스위치 펌웨어(Pico) | 만들었고 에뮬레이터 시험을 통과 | 실물 Pico에서 시험 |
| CSI 수집 | 공개 프로그램과 드라이버를 우리 보드에 맞게 고침. 실물 카드에서 돌고, 1 m 안쪽에서 첫 시험에 합격([결과](https://github.com/DeteCam/receiver/blob/main/csi_capture/첫_관문_시험_결과.md)) | 카메라를 3 m와 6 m에 두고 재기 |
| 위치 추정 | 시뮬레이션으로 방식을 고름. 놓을 수 있는 자리만 쓴 계산도 끝남 | 계산 시간 재기, 화장실 칸막이를 방 지도에 넣어 보기 |
| 카메라 판별 | 공개 데이터로 기준선을 만듦. 목표에는 못 미침 | 실제 기기 신호 모으기 |
| 수신기 프로그램(데몬) | 기기 찾기, 재기, 위치 계산, 앱과 이야기하기를 모두 만듦. 가상 부품으로 확인했고, CM4에서는 켜지는 것까지 봄 | 실제 폰에 붙여 보기, 조립한 머리로 재기 |
| 앱 | 명세와 통신 약속만 있음 | 뼈대를 만들어 가짜 수신기에 붙이기 |
| 서버 · 웹 화면 | 점검을 받아 저장하고 보여 주는 1차 기능을 만듦. 지어낸 점검으로 확인 | 앱과 이어 점검 한 건을 끝까지 받기 |
| 방향과 위치의 실측 | 없음 | 조립 뒤 빈 방부터 측정 |

CSI(채널 상태 정보)는 Wi-Fi 카드가 신호마다 재는 세기와 위상입니다. 방향 계산의 재료입니다.

**카메라 판별의 지금 값.** 공개된 유선 데이터로 시험해 보니 카메라 7대를 모두 찾았지만, 다른 기기 16대 가운데 2대(12.5%)를 잘못 골랐습니다. 목표는 5% 이하입니다. 다른 데이터로 옮기면 카메라 7대 가운데 3대만 찾았습니다([결과](https://github.com/DeteCam/ai/blob/main/evaluation/공개_데이터_기준선_결과.md)).

**가장 먼저 할 세 가지**

1. 새로 온 안테나 스위치(SP16T)를 반품 기간 안에 시험합니다. 판매 글에 칩 이름과 소비 전류가 없어서입니다(U2). [따라 하는 순서](https://github.com/DeteCam/receiver/blob/main/hardware/SP16T_도착_시험.md)와 영상이 있습니다.
2. 첫 관문의 나머지를 넓은 곳에서 잽니다. 첫 관문은 AX210 카드가 카메라 신호에서 두 단자의 위상 차를 안정되게 내는지 보는 시험이고, 안 되면 나머지가 소용없습니다(U5). 1 m 안쪽은 합격했고 3 m와 6 m가 남았습니다([따라 하는 순서](https://github.com/DeteCam/receiver/blob/main/csi_capture/첫_관문_시험.md)).
3. Raspberry Pi 4B에서 위치 계산이 얼마나 걸리는지 잽니다(U30). 목표는 한 자리에 5초입니다. x86 컴퓨터에서는 가장 큰 방도 2.8초에 끝났지만, 4B는 더 느릴 것으로 봅니다.

자세한 순서와 이유는 [할_일.md](할_일.md)에 있습니다.

## 누가 무엇부터 읽나

| 읽는 사람 | 읽는 순서 |
|---|---|
| 교수님 · 심사위원 | [주제_설명서.md](주제_설명서.md), [design/설계_한눈에.md](design/설계_한눈에.md), [회로 설계](https://github.com/DeteCam/receiver/blob/main/hardware/회로_설계.md) |
| 새 팀원 | 이 문서, [AGENTS.md](AGENTS.md), [할_일.md](할_일.md), [design/결정과_근거.md](design/결정과_근거.md), 맡은 저장소의 README |
| AI 에이전트 | 이 문서, [AGENTS.md](AGENTS.md), [할_일.md](할_일.md), [design/결정과_근거.md](design/결정과_근거.md), 맡은 스펙 |
| 조립하는 사람 | [구매_부품_목록.md](구매_부품_목록.md), [출력 안내](https://github.com/DeteCam/receiver/blob/main/hardware/cad/print/README.md), [조립 순서](https://github.com/DeteCam/receiver/blob/main/hardware/조립_순서.md), [한 단계씩 따라 하는 페이지](https://github.com/DeteCam/receiver/blob/main/hardware/assembly_steps/README.md), [처음 켜기와 점검](https://github.com/DeteCam/receiver/blob/main/hardware/처음_켜기와_점검.md) |
| 앱 개발자 | [app README](https://github.com/DeteCam/app/blob/main/README.md), [가짜 수신기 켜기](https://github.com/DeteCam/receiver/blob/main/daemon/README.md), [API 계약](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_계약.md), [API 필드](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_필드.md), [앱 계획](https://github.com/DeteCam/app/blob/main/specs/001-receiver-control/plan.md), [앱 할 일](https://github.com/DeteCam/app/blob/main/specs/001-receiver-control/tasks.md) |
| 서버 · 웹 개발자 | [server README](https://github.com/DeteCam/server/blob/main/README.md), [서버 스펙](specs/001-server-cloud/spec.md), [서버 계획](specs/001-server-cloud/plan.md), [서버 할 일](specs/001-server-cloud/tasks.md), [API 필드](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_필드.md) |
| AI · 위치 추정 개발자 | [ai README](https://github.com/DeteCam/ai/blob/main/README.md), [알고리즘 설계](https://github.com/DeteCam/ai/blob/main/docs/알고리즘_설계.md), [위치 추정 계산 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_위치_추정.md) |

모르는 낱말은 [design/용어집.md](design/용어집.md)에서 찾습니다.

## 저장소 지도

| 저장소 | 담는 것 |
|---|---|
| docs (여기) | 목표와 규칙, 설계의 이유, 위험, 할 일, 부품 목록, 조사 |
| [receiver](https://github.com/DeteCam/receiver) | 수신기 스펙, 회로 · 배선 · 조립, 3D 출력 파일, 펌웨어, CSI 소프트웨어, 데몬과 가짜 수신기, 시뮬레이션 |
| [ai](https://github.com/DeteCam/ai) | 카메라 판별, 방향 · 위치 추정 |
| [app](https://github.com/DeteCam/app) | 스마트폰 앱, 앱과 수신기의 API 계약 |
| [server](https://github.com/DeteCam/server) | 점검 기록을 받아 보여 주는 서버와 웹 화면, 개인정보 검사 |
| [receiver-legacy](https://github.com/DeteCam/receiver-legacy) (비공개, 보관) | 예전 돌판 수신기. 비교 기준으로만 쓰고 고치지 않습니다 |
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
| 블루투스 카메라로 넓힐 때 되는 것과 지금 남겨 둘 것 | [design/블루투스로_넓히기.md](design/블루투스로_넓히기.md) |
| 낱말 풀이 | [design/용어집.md](design/용어집.md) |
| 부품, 가격, 구매 상태 | [구매_부품_목록.md](구매_부품_목록.md) |
| 부품의 실제 치수와 출처 | [research/부품_치수와_무게.md](research/부품_치수와_무게.md) |
| CSI와 위상에 대한 논문 근거 | [research/CSI_수집_근거.md](research/CSI_수집_근거.md) |
| 카메라 판별과 위치 추정 선행 연구 | [research/카메라_판별과_위치_추정_조사.md](research/카메라_판별과_위치_추정_조사.md) |
| 외부 검토에 대한 판정 | [research/외부_검토_판정.md](research/외부_검토_판정.md) |
| 시스템 전체 스펙, 서버 스펙 | [specs/000-system/spec.md](specs/000-system/spec.md), [specs/001-server-cloud/spec.md](specs/001-server-cloud/spec.md) |
| 수신기 요구사항과 벤치 계획 | [receiver 스펙](https://github.com/DeteCam/receiver/blob/main/specs/002-switch-ring-receiver/spec.md) |
| 앱과 수신기가 주고받는 차례와 필드 이름 | app의 [API 계약](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_계약.md)과 [API 필드](https://github.com/DeteCam/app/blob/main/docs/앱_수신기_API_필드.md) |
| 앱이 서버에 올리는 차례, 한도, 거절하는 때 | [서버 스펙](specs/001-server-cloud/spec.md) 8절. 요청과 답의 꼴은 server의 [`openapi.json`](https://github.com/DeteCam/server/blob/main/openapi.json) |
| 만드는 구조와 순서 | 스펙 옆의 `plan.md`와 `tasks.md`([수신기](https://github.com/DeteCam/receiver/tree/main/specs/002-switch-ring-receiver), [앱](https://github.com/DeteCam/app/tree/main/specs/001-receiver-control), [서버](specs/001-server-cloud/)) |
| 회로, 배선, 조립, 켜기 | receiver의 [`hardware/`](https://github.com/DeteCam/receiver/tree/main/hardware) |
| 출력할 판, 색, 순서 | [출력 안내](https://github.com/DeteCam/receiver/blob/main/hardware/cad/print/README.md) |
| 3D 프린터 쓰는 법 | [X1 Carbon 사용법](https://github.com/DeteCam/receiver/blob/main/hardware/cad/print/X1_Carbon_사용법.md) |
| 근접 측정의 대표 숫자(놓을 수 있는 자리만) | receiver의 [놓을 수 있는 자리 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_놓을_수_있는_자리.md) |
| 그 밖의 시뮬레이션 숫자와 조건 | receiver의 [위치 추정 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_위치_추정.md), [머리 덮개 결과](https://github.com/DeteCam/receiver/blob/main/simulation/결과_머리_덮개.md) |
| 학교에 낸 요약 계획서 | [capstone_plan/](capstone_plan/) |
