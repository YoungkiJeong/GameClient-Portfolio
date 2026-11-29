RiteSeekers

Unreal Engine 5.4 · C++17 기반 Action RPG Gameplay Framework 프로젝트

D1 프로젝트와 Lyra Starter Game의 구조를 참고해 GAS 기반 근접 전투를 확장한 개인 Gameplay Programming 프로젝트입니다.
기본 공격과 Relic의 전투 규칙을 분리하고, HairyBeast의 서버 적중 누락을 해결했으며, Free / LockOn 카메라의 화면 구도와 근거리 시야를 개선했습니다.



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

▶ Relic · Execution Runtime 검증 — 부여·발동·해제 및 HP 조건별 동작

YouTube Link

▶ 무기별 공격 애니메이션 비교

YouTube Link

▶ 검·방패 스킬 카메라 연출

YouTube Link

이전 Gameplay & System 시연 영상

▶ Inventory → Equipment → GAS Skill → Animation Layer Pipeline 1

YouTube Link

▶ Inventory → Equipment → GAS Skill → Animation Layer Pipeline 2

YouTube Link

▶ Lyra 기반 Player-Enemy Combat Interaction 및 Hit Reaction

YouTube Link







Project Overview



목표

기존 Gameplay Framework의 역할과 데이터 흐름을 이해하고,
공통 공격·장비·카메라 구조를 유지하면서 근접 전투를 확장하는 것을 목표로 진행했습니다.

주요 구현 및 개선 영역:





HitConfirmed 기반 Combat Relic System



Blood / Execution Relic의 피해 처리와 화면 연출



HairyBeast 서버 적중 판정 및 Hit Reaction



Free / LockOn Camera 프레이밍



무기별 공격 애니메이션 및 Skill Camera 연출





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
      → Sweep → FinalHit
      → GameplayEffect (기본 피해 적용 요청)
      → HitConfirmed (공격자 ASC)
          ├─ Blood     : 출혈 상태 · 주기 피해 · 시각 효과
          └─ Execution : HP 조건 · 추가 피해 · 처치 연출

기본 공격은 유효 적중을 확인하고 기본 피해 적용을 요청합니다.
각 Relic은 적중 이벤트를 받아 서버에서 자신의 발동 조건과 후속 효과를 처리하도록 구성했습니다.





Key Technical Highlights



01. HitConfirmed 기반 Combat Relic System

기본 공격 코드가 Relic별 발동 조건까지 담당하지 않도록 적중 이벤트를 분리했습니다.
Blood는 출혈 피해와 순간·지속 출혈 연출을, Execution은 기본 피해 이후의 생존 여부와 HP 조건에 따른 추가 피해 및 처치 연출을 처리하도록 구성했습니다.

결과 및 검증





Training Dummy에서 HP 63%일 때 Execution 미발동, 26%일 때 추가 피해 30 적용 확인



Relic 해제 후 기본 공격은 유지되고 새로운 추가 효과는 발생하지 않는 것을 확인



HairyBeast Dedicated Server 시험에서 출혈 적용 및 주기 피해 확인



공격 전에 이미 사망한 대상 제외 및 기본 공격만으로 처치한 경우의 연출 분기 확인





02. HairyBeast 서버 적중 누락 해결

공격 애니메이션은 재생되지만 서버에서 피해가 누락되는 문제를 공격 목표 전달, Root Motion, Bone 갱신, Sweep 단계로 나누어 추적했습니다.

HairyBeast의 Bone 갱신 설정과 2타 Montage 참조를 교정했습니다. 이후 별도로 발생한 2타 미적중에서는 Sweep 횟수를 늘려도 해결되지 않아 실제 검 궤적과 NotifyState 판정 구간을 비교하고 Unreal Editor에서 직접 조정했습니다.

결과 및 검증





Client + Dedicated Server 시험에서 한손검 1·2·3타 각각 피해 37 확인 (HP 130 → 93 → 56 → 19)



2타의 Sweep 13회, RawHits 15건에서 FinalHit 1건 및 피해 1회 적용 확인



후속 NotifyState 조정 후 별도 Standalone 및 Client + Dedicated Server 시험에서 공격과 피격 반응 확인





03. Free / LockOn Camera 개선

기존 CameraModeStack을 유지하면서 플레이어 머리와 카메라 조준점의 화면 가로 위치를 기준으로 LockOn 구도를 보정했습니다. Free 모드에서도 머리 위치의 치우침을 줄이도록 화면 좌표 기반 보정을 적용했습니다.

근거리에서는 프레이밍 계산용 가상 조준점의 거리를 제한해 카메라가 과도하게 높아지는 현상을 완화했습니다. 플레이어의 실제 위치와 공격 거리는 변경하지 않았습니다.

결과 및 검증





비슷한 근거리 조건에서 목표 Pitch 약 -75° → -18°로 변화한 것을 확인



Standalone 및 Owning Client + Dedicated Server PIE에서 Free / LockOn 전환과 Head-X 보정 확인





Development & Verification

D1·Lyra의 기존 캐릭터·능력·장비·카메라 구조를 활용하고, Relic 전투 규칙과 서버 적중 판정, 카메라 프레이밍을 개인 구현 및 개선 범위로 확장했습니다. Blood의 시각 표현에는 외부 Niagara 에셋을 전투 상태에 맞게 연결했습니다.

ChatGPT와 Codex를 소스·로그 분석에 활용하고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 실제 플레이 결과를 확인했습니다.

세부 코드, 기술 선택 이유 및 조건별 검증 과정은 게임개발 블로그의 RiteSeekers 프로젝트에서 확인할 수 있습니다.

▶ RiteSeekers 프로젝트 · 기술 자료
