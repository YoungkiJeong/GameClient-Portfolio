RiteSeekers

Unreal Engine 5.4 · C++17 기반 Action RPG Gameplay Framework 프로젝트

D1 프로젝트와 Lyra Starter Game의 구조를 참고해 GAS 기반 근접 전투를 확장한 개인 Gameplay Programming 프로젝트입니다.
Combat Relic, 보스 전투 판정, LockOn 카메라를 중심으로 기존 시스템을 분석하고 기능을 확장하며 실제 플레이 결과를 검증했습니다.



🎮 Portfolio Links

▶ GitHub
YoungkiJeong (PolorFox321)

▶ Game Development Blog
홈 · RiteSeekers 기술소개서



🎬 Gameplay & Technical Evidence

Main Videos

▶ Gameplay & System Demo

YouTube Link

Technical Videos

▶ Blood & Execution Relic — Runtime Verification
Relic 부여·발동·해제와 HP 조건별 전투 효과 검증

YouTube Link

▶ Weapon Animation Layer — 무기별 공격 애니메이션

YouTube Link

▶ Sword & Shield Skill Camera — 스킬 카메라 연출

YouTube Link





Project Overview



목표

Unreal Engine의 Gameplay Framework와 Lyra 기반 시스템의 역할 및 데이터 흐름을 이해하고,
기존 공격·장비·카메라 구조를 유지하면서 새로운 전투 기능을 확장하는 것을 목표로 진행했습니다.

주요 구현 및 개선 영역:





HitConfirmed 기반 Combat Relic System



Blood / Execution Relic의 피해 처리와 화면 연출



HairyBeast 서버 적중 판정 및 Hit Reaction



Free / LockOn Camera 프레이밍



Equipment 기반 무기별 Animation Layer와 Skill Camera 연출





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

Input → Gameplay Ability → Montage / NotifyState
      → Sweep → FinalHit → GameplayEffect (기본 피해 적용 요청)
      → HitConfirmed (공격자 ASC)
          ├─ Blood     : 출혈 상태 · 주기 피해 · 시각 효과
          └─ Execution : HP 조건 · 추가 피해 · 처치 연출

기본 공격은 유효 적중을 확인하고, 각 Relic은 적중 이벤트를 받아 자신의 발동 조건과 후속 효과를 처리하도록 분리했습니다.





Key Technical Highlights



01. HitConfirmed 기반 Combat Relic System

새로운 Relic을 추가할 때마다 기본 공격 코드를 변경하지 않도록 적중 이벤트를 분리했습니다.
Blood는 출혈 피해와 화면 연출을, Execution은 대상의 생존 여부와 HP에 따른 추가 피해를 처리하도록 구성했습니다.





Training Dummy에서 HP 63% 미발동, 26% 발동 및 추가 피해 30 확인



Relic 해제 후 기본 공격 유지 및 새로운 추가 효과 미발동 확인



HairyBeast Dedicated Server 시험에서 출혈 적용 및 주기 피해 확인



02. HairyBeast 서버 적중 누락 해결

공격 애니메이션이 재생돼도 서버 HP가 감소하지 않는 문제를 공격 목표 전달, Root Motion, Bone 갱신, Sweep 단계로 나누어 추적했습니다.
Bone 갱신 설정과 Montage 참조를 교정하고, 이후 별도로 발생한 미적중은 실제 검 궤적과 NotifyState 판정 구간을 비교해 해결했습니다.





Client + Dedicated Server 시험에서 한손검 1·2·3타 각각 피해 37 확인 (HP 130 → 93 → 56 → 19)



2타에서 RawHits 15건이 FinalHit 1건으로 처리되어 피해 1회 적용 확인



후속 NotifyState 조정 후 Standalone 및 Client + Dedicated Server에서 공격과 피격 반응 확인



03. Free / LockOn Camera 개선

기존 CameraModeStack을 유지하면서 플레이어 머리와 조준점의 화면 좌표를 기준으로 카메라 구도를 보정했습니다.
근거리에서는 프레이밍 계산용 조준점의 거리를 제한해 카메라가 과도하게 상승하는 현상을 완화했습니다.





플레이어의 실제 위치와 공격 거리를 바꾸지 않고 카메라 구도 보정



Standalone 및 Owning Client + Dedicated Server PIE에서 Free / LockOn 전환과 보정 확인





Development & Verification

기존 D1·Lyra의 캐릭터·장비·능력·카메라 구조를 바탕으로 전투 규칙과 적중 판정, 카메라 기능을 확장했습니다.
Blood 시각 표현에는 외부 Niagara 에셋을 전투 상태에 맞게 연결했습니다.

ChatGPT와 Codex를 소스·로그 분석에 활용하고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 플레이 결과를 확인했습니다.

세부 코드, 기술 선택 이유와 조건별 검증 과정은 아래 기술소개서에서 확인할 수 있습니다.

▶ RiteSeekers — 전투 효과 확장과 HairyBeast 적중 오류 해결, LockOn 카메라 개선
