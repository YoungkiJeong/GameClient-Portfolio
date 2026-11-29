RiteSeekers

Unreal Engine 5.4 · C++17 기반 Action RPG Gameplay Framework Project

D1 프로젝트와 Lyra Starter Game의 구조를 참고해
Gameplay Ability System(GAS) 기반 근접 전투를 확장한 개인 프로젝트입니다.

기본 공격과 출혈·처형 효과의 역할을 분리하고, HairyBeast의 서버 적중 누락을 해결했습니다.
Free / LockOn 카메라의 화면 구도와 근거리 전투 시야도 개선했습니다.



🎮 Portfolio Links

▶ GitHub
YoungkiJeong (PolorFox321)

▶ Game Development Blog
홈

▶ Technical Portfolio
RiteSeekers — 전투 효과 확장과 HairyBeast 적중 오류 해결, LockOn 카메라 개선





🎬 Gameplay & Technical Evidence



Main Videos

▶ HairyBeast 실전 — Blood·Execution Relic

YouTube Link

▶ HairyBeast 한손검 1·2·3타 — 적중과 서버 피해 확인

YouTube Link

▶ Free ↔ LockOn — 카메라 구도와 근거리 콤보

YouTube Link

Technical Videos

▶ Relic·Execution Runtime 검증 — Training Dummy

YouTube Link





Project Overview



목표

기존 Gameplay Framework의 역할과 데이터 흐름을 이해하고,
공통 공격·장비·카메라 구조를 유지하면서 근접 전투를 확장하는 것을 목표로 진행했습니다.

주요 구현 및 개선 영역:





HitConfirmed 기반 Combat Relic System



GameplayEffect / GameplayCue 기반 피해 처리와 화면 연출 분리



HairyBeast 서버 적중 판정 및 Hit Reaction 개선



화면 좌표 기반 Free / LockOn Camera 보정





Development Environment







Category



Details





Engine



Unreal Engine 5.4





Language



C++17





Framework



D1 · Lyra 기반 Gameplay Framework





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
    ├─ Blood     → 출혈 상태 · 주기 피해 · 연출
    └─ Execution → HP 조건 · 추가 피해 · 처치 연출

기본 공격은 유효 적중 결과를 전달하고, 각 Relic은 자신의 발동 조건과 후속 효과를 처리하도록 구성했습니다.





Key Technical Highlights



1. HitConfirmed 기반 Combat Relic System

새로운 Relic을 추가할 때마다 공통 공격 코드를 수정하지 않도록 HitConfirmed 이벤트를 분리했습니다.
Blood는 GameplayEffect로 주기 피해를 처리하고 GameplayCue로 순간·지속 출혈을 표현합니다. Execution은 기본 피해 적용 후 대상의 생존 여부와 HP에 따라 추가 피해 및 처치 연출을 결정합니다.

결과 및 검증





Training Dummy에서 HP 63%일 때 미발동, 26%일 때 추가 피해 30 적용 확인



Relic 해제 후 기본 공격은 유지하고 새로운 추가 효과는 미발동 확인



HairyBeast Dedicated Server 시험에서 출혈 적용과 주기 피해 확인



공격 전 사망 대상 제외 및 기본 공격으로 처치한 경우의 연출 분기 확인



2. HairyBeast — 서버 적중 누락 해결

공격 애니메이션이 재생돼도 서버 HP가 감소하지 않는 문제를 TargetData, Root Motion, Bone 갱신, Sweep 단계로 나누어 추적했습니다.
HairyBeast의 Bone 갱신 설정과 2타 Montage 참조를 교정했습니다. 이후 별도로 발생한 미적중에서는 Sweep 횟수를 늘려도 해결되지 않아 실제 검 궤적과 NotifyState 판정 구간을 비교하고 Unreal Editor에서 직접 조정했습니다.

결과 및 검증





Client + Dedicated Server 시험에서 한손검 1·2·3타 각각 피해 37 확인 (130 → 93 → 56 → 19)



2타 Sweep 13회, RawHits 15건에서 FinalHit 1건 및 피해 1회 적용 확인



후속 NotifyState 조정 후 별도 Standalone 및 Client + Dedicated Server 시험에서 공격과 피격 반응 확인



3. Free / LockOn Camera — 화면 구도 개선

기존 CameraModeStack을 유지하면서 플레이어 머리와 카메라 조준 기준점의 ScreenX 차이를 이용해 LockOn 구도를 보정했습니다. Free 모드에서는 머리의 목표 화면 위치를 기준으로 보정했습니다.
근거리에서는 프레이밍 계산용 가상 조준점의 거리를 제한해 카메라가 과도하게 높아지는 현상을 완화했습니다.

결과 및 검증





플레이어의 실제 위치와 공격 거리를 변경하지 않고 카메라 구도 보정



비슷한 근거리 조건에서 목표 Pitch 약 -75° → -18° 변화 확인



Standalone 및 Owning Client + Dedicated Server PIE에서 Free → LockOn → Free 전환과 Head-X 보정 확인





Development & Verification

D1·Lyra의 캐릭터·능력·장비·카메라 구조를 활용하고, Relic 전투 규칙과 서버 적중 판정, 카메라 프레이밍을 개인 구현 및 개선 범위로 확장했습니다. Blood 연출에는 외부 Niagara 에셋을 전투 상태에 맞게 연결했습니다.

ChatGPT와 Codex를 소스·로그 분석에 활용하고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 실제 플레이 결과를 확인했습니다.

세부 코드와 기술 선택 이유, 조건별 검증 과정은 상단의 Technical Portfolio에서 확인할 수 있습니다.
