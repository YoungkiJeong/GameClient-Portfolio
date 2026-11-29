RiteSeekers

Unreal Engine 5.4 · C++17 기반 Action RPG Gameplay Framework 프로젝트

D1 프로젝트와 Lyra Starter Game의 구조를 참고해 GAS 기반 근접 전투를 확장한 개인 Gameplay Programming 프로젝트입니다.

기본 공격과 Relic의 전투 규칙을 분리하고, HairyBeast 전투의 서버 적중 누락을 해결했습니다. Free/LockOn 카메라의 화면 구도와 근거리 시야도 개선했습니다.

🎮 Portfolio Links





GitHub — YoungkiJeong



Game Development Blog — RiteSeekers 기술소개서



전체 프로젝트 포트폴리오

🎬 Gameplay & Technical Evidence

Main Video





RiteSeekers — Gameplay & System Demo



Technical Videos





Blood·Execution Relic — 부여·발동·해제 및 HP 조건별 검증



Weapon Animation Layer — 무기별 공격 애니메이션 비교



Sword & Shield Skill Camera — 카메라 전환 및 CameraShake





Project Overview



목표

기존 Gameplay Framework의 역할과 데이터 흐름을 이해하고, 공통 공격·장비·카메라 구조를 유지하면서 전투 기능을 확장하는 것을 목표로 진행했습니다.

My Contributions





HitConfirmed 기반 Blood·Execution Relic의 전투 규칙 확장



HairyBeast의 서버 적중 누락 원인 추적 및 공격 판정 수정



Free/LockOn 카메라의 화면 좌표 기반 보정 및 근거리 시야 개선



무기별 공격 애니메이션과 검·방패 스킬 카메라 연출 연결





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



Animation Blueprint · AnimMontage · Animation Layer





Enemy AI



Behavior Tree





Camera



CameraModeStack





IDE



Visual Studio 2022





Platform



Windows





Core Architecture



Gameplay Framework Flow

Input → Gameplay Ability → Montage / NotifyState → Sweep → FinalHit

GameplayEffect (기본 피해 적용 요청) → HitConfirmed → 공격자 ASC





Blood: 출혈 상태·주기 피해 및 GameplayCue 연출



Execution: 생존 여부·HP 조건에 따른 추가 피해 및 처치 연출



Key Technical Highlights



1. HitConfirmed 기반 Combat Relic System

기본 공격이 Relic별 발동 조건까지 처리하지 않도록 적중 이벤트를 분리했습니다. Blood·Execution이 각자의 조건을 판단하고 후속 효과를 처리하도록 구성했습니다.





Blood의 주기 피해와 순간·지속 출혈 연출을 분리했습니다.



Execution은 기본 피해 적용 후 생존한 대상의 HP가 30% 이하일 때 추가 피해를 적용합니다.



Training Dummy에서 HP 63% 미발동, 26% 발동 및 추가 피해 30을 확인했습니다. Relic 해제 후 새로운 공격의 추가 효과가 발생하지 않는 것도 확인했습니다.



2. HairyBeast — 서버 적중 누락 해결

공격 애니메이션이 재생돼도 서버 HP가 감소하지 않는 문제를 공격 목표 전달, Root Motion, Bone 갱신, Sweep 단계로 나눠 추적했습니다. HairyBeast의 Bone 갱신 설정과 Montage 참조를 교정했고, 이후 별도로 발생한 미적중 문제는 실제 검의 궤적과 NotifyState 판정 구간을 비교해 수정했습니다.





Client + Dedicated Server에서 한손검 1·2·3타의 피해를 각각 37로 확인했습니다. HP: 130 → 93 → 56 → 19.



2타의 Sweep 13회, RawHits 15건에서 FinalHit 1건 및 피해 1회 적용을 확인했습니다.



별도 후속 시험에서 NotifyState 조정 후 Standalone 및 Client + Dedicated Server의 공격과 피격 반응을 확인했습니다.



3. Free/LockOn Camera — 화면 구도 개선

기존 CameraModeStack을 유지하며 플레이어 머리와 조준점의 화면 가로 위치를 기준으로 카메라를 보정했습니다. 근거리에서는 프레이밍 계산용 가상 조준점의 거리를 제한해 카메라가 과도하게 올라가는 현상을 완화했습니다.





플레이어의 실제 위치와 공격 거리를 변경하지 않고 카메라 구도를 보정했습니다.



Standalone 및 Owning Client + Dedicated Server PIE에서 Free/LockOn 전환과 Head-X 보정을 확인했습니다.





Development & Verification

ChatGPT와 Codex를 소스·로그 분석에 활용하고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 실행 결과를 확인했습니다. 기존 D1·Lyra 구조와 외부 Niagara 에셋을 활용한 범위는 개인 확장 구현과 구분했습니다.

세부 기술 선택 이유, 코드 및 검증 과정은 RiteSeekers 기술소개서에서 확인할 수 있습니다.
