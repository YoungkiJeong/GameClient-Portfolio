RiteSeekers

Unreal Engine 5.4 · C++17 기반 Action RPG Gameplay Framework Project

D1 프로젝트와 Lyra Starter Game의 구조를 참고해 GAS 기반 근접 전투를 확장한 개인 Gameplay Programming 프로젝트입니다.
기본 공격과 Relic의 전투 규칙을 분리하고, HairyBeast의 서버 적중 누락을 해결하며 Free / LockOn 카메라의 화면 구도를 개선했습니다.



🎮 Portfolio Links

▶ GitHub
YoungkiJeong (PolorFox321)

▶ Game Development Blog
홈 · RiteSeekers 프로젝트



🎬 Gameplay & Technical Evidence

Main Videos

▶ Gameplay & System Demo

YouTube Link

Technical Videos

▶ Relic · Execution Runtime 검증 — Training Dummy

YouTube Link







Project Overview



목표

Unreal Engine의 Gameplay Framework와 Lyra 기반 시스템의 동작 흐름을 이해하고,
기존 공격·장비·카메라 구조를 유지하면서 근접 전투를 확장하는 것을 목표로 진행했습니다.

주요 구현 및 개선 영역:





HitConfirmed 기반 Combat Relic System



Blood / Execution의 피해 처리와 GameplayCue 연출



HairyBeast 서버 적중 판정 및 Hit Reaction



Free / LockOn Camera 프레이밍





Development Environment







Category



Details





Engine



Unreal Engine 5.4





Language



C++17





Framework



D1 · Lyra Starter Game 기반 확장





Ability System



Gameplay Ability System (GAS)





Animation



Animation Blueprint · AnimMontage





Enemy AI



Behavior Tree





Camera



CameraModeStack





IDE



Visual Studio 2022





Platform



Windows





Core Architecture



Combat Framework Flow

Melee — Target / HitResult 확인
    ↓ GameplayEffect — 기본 피해 적용 요청
    ↓ HitConfirmed — 공격자 ASC에 적중 이벤트 전달
CombatAugmentPassiveBase — 서버 권한 / 대상 유효성 검사
    ├─ Blood     → 출혈 상태 · 주기 피해 · GameplayCue
    └─ Execution → 생존 여부 · HP 조건 · 추가 피해 / 처치 연출

기본 공격은 적중 결과를 전달하고, 각 Relic이 자신의 발동 조건과 후속 효과를 처리하도록 구성했습니다.





Key Technical Highlights



01. HitConfirmed 기반 Combat Relic System

새로운 Relic을 추가할 때마다 공통 공격 코드를 수정하지 않도록 적중 이벤트를 분리했습니다.
Blood는 출혈 피해와 화면 연출을, Execution은 기본 피해 이후의 생존 여부와 HP에 따른 추가 피해 및 처치 연출을 담당하도록 구성했습니다.

결과 및 검증





Training Dummy에서 HP 63%일 때 미발동, 26%일 때 추가 피해 30 적용을 확인했습니다.



Relic 해제 후 기본 공격은 유지되고 새로운 추가 효과는 발생하지 않는 것을 확인했습니다.



HairyBeast Dedicated Server 시험에서 출혈 적용과 주기 피해를 확인했습니다.



공격 전에 이미 사망한 대상과 기본 공격으로 처치한 대상의 처리 조건을 구분했습니다.





02. HairyBeast — 서버 적중 누락 해결

공격 애니메이션은 재생되지만 서버에서 피해가 누락되는 문제를 공격 목표 전달, Root Motion, Bone 갱신, Sweep 단계로 나누어 추적했습니다.

HairyBeast의 Bone 갱신 설정과 2타 Montage 참조를 교정했습니다. 이후 별도로 발생한 미적중 문제는 Sweep 횟수를 늘려도 해결되지 않아, 실제 검 궤적과 NotifyState 판정 구간을 비교하고 Unreal Editor에서 직접 조정했습니다.

결과 및 검증





Client + Dedicated Server 시험에서 한손검 1·2·3타 각각 피해 37, 보스 HP 130 → 93 → 56 → 19를 확인했습니다.



2타의 접촉 후보 15건(RawHits)이 유효 적중 1건(FinalHits)으로 처리되어 피해가 한 번만 적용됐습니다.



후속 NotifyState 조정 후 별도 Standalone 및 Client + Dedicated Server 시험에서 공격과 피격 반응을 확인했습니다.





03. Free / LockOn Camera — 화면 구도 개선

기존 CameraModeStack을 유지하면서 플레이어 머리와 조준 기준점의 화면 가로 위치를 이용해 LockOn 구도를 보정했습니다. Free 모드에서도 머리 위치의 치우침을 줄이도록 화면 좌표 기반 보정을 적용했습니다.

근거리에서는 프레이밍 계산용 가상 조준점의 거리를 제한해 시야가 과도하게 높아지는 현상을 완화했습니다. 플레이어의 실제 위치나 공격 거리는 변경하지 않았습니다.

결과 및 검증





비슷한 근거리 조건에서 목표 Pitch가 약 -75° → -18°로 변화한 것을 확인했습니다.



Standalone 및 Owning Client + Dedicated Server PIE에서 Free / LockOn 전환과 Head-X 보정을 확인했습니다.





Development & Verification

D1·Lyra의 기존 캐릭터·능력·장비·카메라 구조를 활용하고, Relic의 후속 전투 규칙, 서버 적중 판정, 카메라 프레이밍을 개인 구현 및 개선 범위로 확장했습니다. Blood의 화면 표현에는 외부 Niagara 에셋을 전투 상태에 맞게 연결했습니다.

ChatGPT와 Codex를 소스·로그 분석에 활용하고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 실제 플레이 결과를 확인했습니다.

세부 구현 코드와 기술 선택 이유, 조건별 검증 과정은 RiteSeekers 프로젝트의 기술 자료에서 확인할 수 있습니다.





🎬 Related Gameplay Videos

▶ 무기별 공격 애니메이션 비교

YouTube Link

▶ 검·방패 스킬 카메라 연출

YouTube Link

▶ Inventory → Equipment → GAS Skill → Animation Layer Pipeline 1 / 2

YouTube Link — 1 · YouTube Link — 2

▶ Lyra 기반 Player-Enemy Combat Interaction 및 Hit Reaction

YouTube Link
