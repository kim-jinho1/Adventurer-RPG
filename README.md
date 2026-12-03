# 모험가 RPG (Adventurer RPG)

필드에서 모은 재료로 장비를 만들어 더 깊은 던전으로 나아가는 제작 중심 3D 액션 어드벤처 RPG입니다.
Android 실기기에서 프로파일러로 병목을 찾아 줄여 나간 **모바일 최적화 과정**이 이 프로젝트의 중심입니다.
2026년도 2학기 유니티 모바일 수업 과제로 시작해, 과제 종료 후에도 개인적으로 개선 작업 중입니다.

- **포트폴리오**: [모험가 RPG (노션)](https://www.notion.so/3f2048b7ae348123adf4e4bfcd2b6179)
- **플레이 영상**: https://youtu.be/_4AAPZbDJ-c
- **인원 · 기간**: 1명 · 2026.09.02 ~ 진행 중
- **엔진**: Unity 6 (6000.5.5f1) · C# · URP · Android / PC
- **측정 기기**: Galaxy A55 5G (Exynos 1480 / Xclipse 530)

| 전투 | 제작 | 장비 |
|---|---|---|
| ![전투](Docs/Media/01_Combat.gif) | ![제작](Docs/Media/06_Craft.gif) | ![장비](Docs/Media/07_Equip.gif) |

> 영상과 GIF는 **10/20 빌드**로 녹화했습니다. 아래 리팩토링 · 풀링 · 싼 블룸 적용 전 화면입니다.

> 이 저장소는 **코드 열람용**입니다. `Assets/Code`와 작업 규칙 문서, 프로파일링 기록만 들어 있고
> 씬 · 프리팹 · 아트 · 유료 에셋은 빠져 있어서 이 저장소만으로는 빌드되지 않습니다.
> 원본 저장소는 유료 에셋이 들어 있어 공개하지 않았습니다.

## 먼저 볼 코드

- **모듈 조합** — 책임 하나당 모듈 하나, 다른 모듈은 인터페이스로 받습니다
  - `Assets/Code/Modules/` · `Assets/Code/Agents/Agent.cs`
- **작업 흐름** — 채집 · 제작 작업 요청을 한곳에서 들고, 상호작용 모듈은 찾기 · 말풍선만 맡습니다
  - `Assets/Code/Interactions/WorkModule.cs`
- **인벤토리** — 밖에는 읽기 전용(`IReadOnlyInventoryItem`), 넣기 전에 `CanAddItems`로 공간을 검사합니다
  - `Assets/Code/Inventories/InventoryModule.cs`
- **줍기** — 줍기를 받을지는 플레이어 쪽이 정합니다. 가방이 차면 대기 줄에 두고 알림은 한 번만 냅니다
  - `Assets/Code/Inventories/ItemCollectorModule.cs` · `Assets/Code/Items/Drops/ItemPickup.cs`
- **드랍 공유** — 적 드랍과 채집 넘침이 같은 "바닥에 뿌리기"를 씁니다
  - `Assets/Code/Items/Drops/ItemScatterSO.cs`
- **장비** — 슬롯 규칙을 표 SO 하나에 모았습니다
  - `Assets/Code/Equipments/EquipmentModule.cs` · `EquipSlotTableSO.cs`
- **창 뼈대** — 창은 칸 번호만 넘기고, 버튼 행동은 아이템이 정합니다
  - `Assets/Code/UIs/AbstractPanel.cs` · `Assets/Code/Items/IItemAction.cs`
- **오브젝트 풀** — 이펙트 · 드랍 아이템 풀링, 지역을 떠나기 전 회수
  - `Assets/Code/Pools/` · `Assets/Code/Combats/Feedbacks/PoolingEffect.cs`
- **저장** — 원자 저장, 깨진 파일은 따로 뺍니다
  - `Assets/Code/GameSystems/Saves/SaveManager.cs`
- **적 AI** — Unity Behavior 그래프에서 쓰는 커스텀 노드
  - `Assets/Code/Agents/Enemies/BT/`

## 모바일 최적화

전체 과정과 원자료는 [`Docs/Profiling/ProfilingLog.md`](Docs/Profiling/ProfilingLog.md)에 시간순으로 있습니다.
모두 **Galaxy A55 실기기, Development Build** 측정값이며, 프레임별 값의 중앙값으로 비교했습니다.

### 1. GPU — 렌더 스케일로 병목 가르기

렌더 스케일을 해결책이 아니라 **픽셀 병목인지 가르는 도구**로 썼고, 픽셀 병목으로 진단했습니다.

| 장소 | 전 | 후 | 비고 |
|---|---|---|---|
| 숲 | 37.1ms | **30.6ms** | 중앙값 기준 30fps 목표 이내, 33ms를 넘는 프레임은 남음 |
| 마을 | 49.2ms | **36.9ms** (−25%) | 아직 33ms 초과 |

- 숨은 가구 삼각형 251k를 빼 보는 상한선 실험으로 "가려진 삼각형이 원인"이라는 가설을 기각했습니다.
- 같은 설정을 다시 재도 약 4ms 흔들려서, 그보다 작은 효과(블룸만, 모션 블러만)는 결론 내지 않았습니다.

### 2. CPU — 공격 순간 오브젝트 풀링

공격 구독자에 `ProfilerMarker`를 달아 기준값을 잰 뒤, 같은 조건 · 같은 경로로 재측정했습니다.
리팩토링과 풀링을 한 번에 넣지 않으려고 **리팩토링 커밋 → 기준값 → 풀링 → 재측정** 순서를 지켰습니다.

| 항목 | 풀링 전 | 미리 만들기 0 | 미리 만들기 3 · 6 |
|---|---|---|---|
| `AttackTrigger` Total 중앙값 (일반 공격, 맞음) | 1.31ms | 0.75ms | **0.50ms (−62%)** |
| 공격 안 `Instantiate` | 6개 모두 1회 | 7개 중 3개 1회 | 0회 |

소리는 풀링하지 않았습니다. BroAudio에 자체 풀이 있고 측정값도 0.00 ~ 0.02ms였습니다.
절대값이 1ms 안쪽이라 "렉을 없앴다"가 아니라 "공격마다 생기던 생성 비용을 0회로 줄였다"고 봅니다.

### 3. 같은 외관 유지 — "끄기만 하면 최적화가 아니다"

1번이 블룸과 모션 블러를 끈 결과라, 외부 피드백을 받고 외관을 되살리는 쪽을 시험했습니다.

- **FSR 업스케일 — 시험하고 버림.** 앱 안 버튼으로 켜고 꺼서 측정한 결과 GPU가 마을 +5.3ms, 숲 +4.4ms 늘었습니다.
- **싼 블룸 — 켬.** Quarter · 반복 4 · 고품질 끔으로 켜고 끄며 측정했을 때 비용 차이가 측정 흔들림 안쪽이었습니다.
- **최종 설정**: 렌더 스케일 0.7 · 업스케일 Auto · 싼 블룸 켬 · 모션 블러 끔 · 색 보정과 톤매핑 유지.

아래는 렌더 스케일 0.85 + 블룸 · 모션 블러 켬(왼쪽)과 0.7 + 끔(오른쪽)을 같은 프레임에서 찍은 비교입니다(에디터 촬영, 싼 블룸 적용 전).

| 이전 | 최종 |
|---|---|
| ![숲 이전](Docs/Profiling/screenshots/79_editor_Forest_before_085_bloom_on.png) | ![숲 최종](Docs/Profiling/screenshots/80_editor_Forest_final_07_bloom_off.png) |
| ![마을 이전](Docs/Profiling/screenshots/81_editor_Village_before_085_bloom_on.png) | ![마을 최종](Docs/Profiling/screenshots/82_editor_Village_final_07_bloom_off.png) |
| ![밝은 곳 이전](Docs/Profiling/screenshots/83_editor_Village_Bright_before_085_bloom_on.png) | ![밝은 곳 최종](Docs/Profiling/screenshots/84_editor_Village_Bright_final_07_bloom_off.png) |

`ProfilingLog.md`에 나오는 다른 스크린샷 번호는 이 저장소에 없습니다. 위 6장만 넣었습니다.

## 출처

작성 주체별 구분입니다.

| 부분 | 출처 |
|---|---|
| 모듈 · `Agent` · FSM · 스탯 · 데미지 캐스터 · `IndexedAsset` · `AnimParamSO`의 뼈대 | 수업 프로젝트 구조에서 출발해 3D · 이 게임에 맞게 고침 |
| 오브젝트 풀 (`Assets/Code/Pools/`) | 수업 라이브러리 GondrLib에서 가져와, 위치를 잡은 뒤 켜기 · 꺼낸 것 추적(중복 Push 무시) · 돌려놓을 때 정리(`CleanUpItem`) · 지역 이동 회수 · 최대 개수를 더함 |
| 저장 (`Assets/Code/GameSystems/Saves/`) | 수업 코드에서 출발해 대부분 직접 다시 짬 |
| 이벤트 버스 (`Assets/Code/CoreSystem/Bus/`) | 수업 코드 |
| 수집 · 제작 첫 버전 (아이템 · 인벤토리 · 제작 · 채집 · UI) | AI 코딩 에이전트(Claude Code)가 작성 → 아래 리팩토링으로 다시 짬 |

### 누가 무엇을 했나

| 작업 | 본인 | Claude Code |
|---|---|---|
| 수집 · 제작 다시 짜기 (7개 영역), 숨어 있던 버그 | 구조 선택(A/B안) 전부, 코드 대부분 | 단계별 가이드 · 리뷰, 뷰 · 프리팹 연결, 일부 단계 코드 |
| 오브젝트 풀 | 범위 결정, 풀 아이템 설정 · 정리 인터페이스 코드, 측정 해석 | 풀 관리자 · 이펙트 풀링 · 아이템 줍기 · 지역 이동 시 회수 코드, 에셋 · 씬 연결, 캡처 숫자 추출 |
| GPU 최적화 | 병목 진단, 실험 진행 여부 결정, 결과 해석, 채택 판단 | 실험 제안, 설정 변경, 측정 값 추출, 최종 설정 조합 제안, 비교용 토글 버튼 |
| 코드 정리 (이름 · 주석 · 형식) | 결정 승인 | 수정 전부 |

## AI 에이전트와 개발한 방식

[`CLAUDE.md`](CLAUDE.md)와 [`Assets/Code/CLAUDE.md`](Assets/Code/CLAUDE.md)가 에이전트가 작업 때마다 읽는 **규칙 문서**입니다.
코드 수정 전 사용자 확인, 설계 관례, 컨벤션, 디버깅 절차가 들어 있습니다.

단계마다 [`cs-review`](.claude/skills/cs-review/SKILL.md)로 리뷰하고 → 지적을 반영하고 → 컴파일하고 → 직접 플레이로 확인한 뒤 커밋했습니다.
리뷰에서 실제로 잡은 예로 채집 보상 넘침 개수가 누적되는 버그, 장비 불러오기 버그가 있습니다.

**구조를 다시 짤 때** — 수집 · 제작 첫 버전은 에이전트가 빠르게 만들었지만 제가 설명할 수 없는 구조여서 다시 짰습니다. 고칠 곳 정리와 리뷰는 에이전트가, 구조 선택과 코드 작성은 제가 했습니다.

![수집 · 제작을 다시 짠 과정 (AI / 나)](Docs/ai-process/rpg_refactor.png)

**최적화할 때** — 에이전트가 질문하며 다음 실험을 제안하고, 실험할지 정하고 결과를 해석한 건 제가 했습니다.

![GPU 병목을 찾은 과정 (AI / 나)](Docs/ai-process/rpg_gpu.png)

## 의존성 (이 저장소에 포함되지 않음)

Unity Behavior · Cinemachine · Input System · URP · TextMesh Pro · BroAudio
