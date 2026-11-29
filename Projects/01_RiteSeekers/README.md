RiteSeekers
Unreal Engine 5.4 · C++17 기반 Action RPG Gameplay Framework 프로젝트

D1 프로젝트와 Lyra Starter Game의 Gameplay Framework를 참고해, GAS 기반 근접 전투를 확장한 개인 Gameplay Programming 프로젝트입니다.

기존 공격 구조에 Blood·Execution Relic을 연결하고, HairyBeast 전투의 서버 적중 누락을 해결했습니다. Free/LockOn 카메라의 화면 구도와 근거리 시야도 개선했습니다.
🎮 Portfolio Links
▶ GitHub
YoungkiJeong (PolorFox321)

▶ Game Development Blog
RiteSeekers 프로젝트 · 기술소개서 · 개발 기록 | 블로그 홈
🎬 Gameplay & Technical Evidence
Main Video
▶ RiteSeekers — Gameplay & System Demo
Technical Videos
구현 사례	시연 영상
Blood·Execution Relic	Training Dummy — Relic 부여·발동·해제 및 HP 조건별 검증
Weapon Animation Layer	장착 무기에 따라 달라지는 공격 애니메이션
Skill Camera	검·방패 스킬의 카메라 전환과 CameraShake


Project Overview
목표
기존 Gameplay Framework의 역할과 데이터 흐름을 이해하고, 공통 공격·장비·카메라 구조를 유지하면서 필요한 전투 기능을 확장하는 것을 목표로 진행했습니다.
- 기본 공격과 Relic의 후속 전투 효과 분리
- 실제 검의 움직임과 서버 충돌 판정의 일치
- 무기별 공격 동작과 Skill Camera 표현 연결
- Free/LockOn 전환 및 근거리 전투의 화면 구도 개선
My Contributions
D1·Lyra의 캐릭터·능력·장비·카메라 구조를 바탕으로 HitConfirmed 이벤트와 Blood·Execution의 후속 규칙을 확장했습니다. Blood의 화면 표현은 외부 Niagara 에셋을 전투 상태에 맞게 연결했습니다. HairyBeast의 서버 적중 누락을 추적하고, Bone 갱신 설정과 Montage 참조 및 NotifyState 판정 구간을 교정했습니다. 카메라는 기존 CameraModeStack을 유지하며 화면 좌표 기반 보정을 추가했습니다.

ChatGPT·Codex를 소스와 로그 분석에 활용했고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 플레이 결과를 확인했습니다.
Development Environment
Category	Details
Engine	Unreal Engine 5.4
Language	C++17
Framework	D1 · Lyra Starter Game 기반 확장
Ability System	Gameplay Ability System (GAS)
Animation	Animation Blueprint · AnimMontage · Animation Layer
AI	Behavior Tree
Camera	CameraModeStack
IDE	Visual Studio 2022
Platform	Windows


Core Architecture
Gameplay Framework Flow
Input → Gameplay Ability → Montage / NotifyState
                               ↓
                       Sweep → FinalHit
                               ↓
                GameplayEffect (기본 피해 적용 요청)
                               ↓
               HitConfirmed → 공격자 ASC
                        ├─ Blood → 출혈 상태·주기 피해
                        └─ Execution → HP 조건·추가 피해
기본 공격은 유효한 적중을 확인하고 피해 적용을 요청하며, 각 Relic은 적중 이벤트를 받아 자신의 발동 조건을 처리합니다. 피해와 상태는 GameplayEffect, Blood의 시각 표현은 GameplayCue로 구분했습니다.
Key Technical Highlights
1. HitConfirmed 기반 Blood·Execution Relic 확장
기본 공격에서 Relic별 조건을 직접 처리하면 새로운 효과를 추가할 때마다 공통 공격 코드를 수정해야 합니다. 이를 피하기 위해 적중 결과를 HitConfirmed로 전달하고, Blood와 Execution이 각자의 조건을 판단하도록 역할을 나눴습니다.
- Blood: GameplayEffect의 주기 피해와 GameplayCue의 순간·지속 출혈 연출을 분리했습니다.
- Execution: 기본 피해 적용 후 살아 있는 대상의 HP가 30% 이하일 때 추가 피해를 적용하고, 생존·처치 및 이미 사망한 대상의 예외를 구분했습니다.
- 검증: Training Dummy에서 HP 63%일 때 미발동, 26%일 때 추가 피해 30 적용을 확인했습니다. Relic 해제 후 새 공격에는 추가 효과가 발생하지 않는 것도 확인했습니다.
2. HairyBeast 서버 적중 누락 해결
공격 애니메이션이 재생돼도 서버 HP가 줄지 않는 문제를 공격 목표 전달, Root Motion, Bone 갱신, Sweep 단계로 나눠 추적했습니다.

HairyBeast의 Bone 갱신 설정과 2타 Montage 참조를 교정했습니다. 이후 별도로 발생한 2타 미적중은 Sweep 횟수를 늘리는 방식으로 해결되지 않아 실제 검의 궤적과 NotifyState 판정 구간을 비교하고 Unreal Editor에서 직접 조정했습니다.
- Client + Dedicated Server: 한손검 1·2·3타의 피해를 각각 37로 확인했습니다. HP는 130 → 93 → 56 → 19로 감소했습니다.
- 중복 피해 검증: 2타의 Sweep 13회, RawHits 15건이 FinalHit 1건으로 정리되어 피해가 한 번만 적용됐습니다.
- 후속 수정: 별도 Standalone 및 Client + Dedicated Server 시험에서 NotifyState 조정 후 공격과 피격 반응을 확인했습니다.
3. Free/LockOn 카메라 프레이밍 개선
카메라의 기본 Offset이 같아도 애니메이션에 따라 플레이어 머리의 화면 위치가 달라졌습니다. 기본 위치를 다시 조정하는 대신, 머리와 조준점의 ScreenX를 기준으로 남은 화면 오차를 보정했습니다.
- Free/LockOn: 모드별 목표 위치를 구분하고 Dead Zone·보정량 제한·보간을 적용했습니다.
- 근거리 전투: 프레이밍 계산에 사용하는 가상 조준점의 수평 거리만 제한해, 플레이어 이동이나 실제 공격 거리를 바꾸지 않고 과도한 카메라 상승을 완화했습니다.
- 검증: Standalone 및 Owning Client + Dedicated Server PIE에서 Head-X 보정과 모드 전환을 확인했습니다.
Runtime Verification
Training Dummy에서 Relic 부여·발동·해제 및 사망 대상 예외를 조건별로 시험했습니다. HairyBeast Dedicated Server에서는 Blood의 출혈 적용과 주기 피해 로그도 확인했습니다.

전투와 카메라의 검증은 각 기능의 시험 환경을 구분해 진행했으며, 위 결과는 해당 시나리오에서 확인한 기록입니다.
Related Gameplay Features
장착 무기에 맞는 Animation Layer를 연결해 공격 동작을 구분했습니다. Sword Skill은 근접 카메라로 전환했다가 복귀하고, Shield Skill은 타격 순간 CameraShake를 재생하도록 구성했습니다.

세부 구현 과정, 기술 선택 이유, 코드 및 실행 기록은 RiteSeekers 기술소개서와 개발 기록에서 확인할 수 있습니다.
<!-- 신규 기술 영상은 실제 공개 URL을 확보한 뒤 추가:
- HairyBeast 실전 — Blood·Execution Relic
- HairyBeast 한손검 1·2·3타 — 적중과 서버 피해 확인
- Free ↔ LockOn — 카메라 구도와 근거리 콤보
-->
