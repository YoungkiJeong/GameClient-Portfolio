# RiteSeekers

Unreal Engine 5.4 기반 C++17 Action RPG Gameplay Framework Project

D1 프로젝트와 Lyra Sample의 구조를 참고해  
GAS 기반 전투 효과 확장, 보스 적중 판정 및 카메라 개선을 진행한 개인 프로젝트입니다.

---

## 🎮 Portfolio Links

▶ GitHub  
[YoungkiJeong (PolorFox321)](https://github.com/YoungkiJeong)

▶ Game Development Blog  
[홈](https://notion-blog-nextjs-ten.vercel.app/)

▶ Technical Portfolio  
[전투 효과 확장과 HairyBeast 적중 오류 해결, LockOn 카메라 개선](https://notion-blog-nextjs-ten.vercel.app/blog/riteseekers-gameplay-portfolio)

---

## 🎬 Gameplay & Technical Evidence

### Main Videos

▶ HairyBeast 실전 — Blood·Execution Relic

[YouTube Link](https://youtu.be/a_hDBTiMkOw)

▶ HairyBeast 한손검 1·2·3타 — 적중과 서버 피해 확인

[YouTube Link](https://youtu.be/La6BH8Fl_m8)

▶ Free ↔ LockOn — 카메라 구도와 근거리 콤보

[YouTube Link](https://youtu.be/roAn0EWVHW4)

▶ Relic·Execution Runtime 검증 — Training Dummy

[YouTube Link](https://youtu.be/r5OaEf5oNvM)

---

# Project Overview

## 목표

기존 Gameplay Framework의 역할과 데이터 흐름을 이해하고,  
공통 공격·장비·카메라 구조를 유지하면서 근접 전투를 확장하는 것을 목표로 진행했습니다.

주요 구현 및 개선 영역:

- HitConfirmed 기반 Combat Relic System
- Blood / Execution의 피해 처리 및 화면 연출
- HairyBeast 서버 적중 판정 개선
- Free / LockOn Camera 화면 구도 개선

---

# Development Environment

| Category | Details |
| --- | --- |
| Engine | Unreal Engine 5.4 |
| Language | C++17 |
| Framework | D1 · Lyra 기반 Gameplay Framework |
| Ability System | Gameplay Ability System (GAS) |
| Animation | Animation Blueprint · AnimMontage |
| Enemy AI | Behavior Tree |
| Camera | CameraModeStack |
| IDE | Visual Studio 2022 |
| Platform | Windows |

---

# Core Architecture

## Combat Framework Flow

`Melee → GameplayEffect → HitConfirmed → CombatAugmentPassiveBase`

- Blood: 출혈 상태 · 주기 피해 · GameplayCue 연출
- Execution: 생존 여부 · HP 조건 · 추가 피해 · 처치 연출

기본 공격은 유효 적중을 확인하고 기본 피해 적용을 요청하며, 각 Relic은 서버에서 자신의 발동 조건과 후속 효과를 처리합니다.

---

# Key Technical Highlights

## 1. HitConfirmed 기반 Combat Relic System

Relic의 종류가 늘어날 때마다 기본 공격 코드를 수정하지 않도록 적중 이벤트를 분리했습니다. Blood의 주기 피해와 시각 효과를 GameplayEffect와 GameplayCue로 나누고, Execution은 기본 피해 이후의 생존 여부와 HP를 기준으로 처리했습니다.

**결과 및 검증**

- HP 63%에서 미발동, 26%에서 추가 피해 30 적용 확인
- Relic 해제 후 새로운 추가 효과 미발동 및 사망 대상 공격 차단 확인
- HairyBeast Dedicated Server 시험에서 출혈 적용 및 주기 피해 확인

## 2. HairyBeast 서버 적중 누락 해결

공격 동작이 재생돼도 서버 HP가 감소하지 않는 문제를 TargetData, Root Motion, Bone 갱신, Sweep 단계로 나누어 추적했습니다. HairyBeast에 한정해 Bone 갱신 설정과 2타 Montage 참조를 교정했습니다.

이후 별도로 발생한 2타 미적중은 Sweep 횟수를 늘려도 해결되지 않아, 실제 검 궤적과 NotifyState 판정 구간을 비교하고 Unreal Editor에서 직접 조정했습니다.

**결과 및 검증**

- Client + Dedicated Server에서 한손검 1·2·3타 각각 피해 37 확인 (`130 → 93 → 56 → 19`)
- 2타 접촉 후보 15건 → 유효 적중 1건 → 피해 1회 적용 확인
- 후속 NotifyState 조정 후 별도 Standalone 및 Client + Dedicated Server 시험에서 공격과 피격 반응 확인

## 3. Free / LockOn Camera 개선

플레이어 머리와 카메라 조준점의 ScreenX를 기준으로 화면 구도를 보정했습니다. 근거리에서는 프레이밍 계산용 가상 조준점의 거리를 제한해 카메라가 과도하게 높아지는 현상을 완화했습니다.

**결과 및 검증**

- 플레이어의 실제 위치와 공격 거리를 변경하지 않고 카메라 구도 개선
- 비슷한 근거리 조건에서 목표 Pitch 약 `-75° → -18°` 변화 확인
- Standalone 및 Owning Client + Dedicated Server PIE에서 Free / LockOn 전환과 Head-X 보정 확인

---

# Development & Verification

D1·Lyra의 기존 구조를 바탕으로 전투 규칙, 서버 적중 판정, 카메라 기능을 확장했습니다. Blood의 시각 효과에는 외부 Niagara 에셋을 연결했습니다.

ChatGPT와 Codex를 소스·로그 분석에 활용하고, Unreal Editor에서 공격 판정 구간을 직접 조정하며 실제 플레이 결과를 확인했습니다.

세부 코드와 기술 선택 이유, 조건별 검증 과정은 상단의 Technical Portfolio에서 확인할 수 있습니다.
