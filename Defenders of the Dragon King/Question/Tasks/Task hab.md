# Defenders of the Dragon King – Tasks Graph

[[Defenders_of_the_Dragon_King_Concept]]와 연결되는 작업 그래프입니다. 1인 개발자가 2025-11-07(금) 공모전 제출 마감 전에 완성할 수 있도록 일주일 분량으로 재구성했습니다.

## Graph Overview
```mermaid
mindmap
  root((Defenders_of_the_Dragon_King_Concept))
    T0 Scope & Schedule
      T0.1 Confirm MVP feature list
      T0.2 Build one-week calendar
      T0.3 Risk list & contingency
    T1 Core Loop MVP
      T1.1 Finalize board layout baseline
      T1.2 Implement enemy wave driver
      T1.3 Wire card effect execution
      T1.4 Implement card control modes
      T1.5 Resource systems
    T2 Content Lock
      T2.1 Author minimal card set
      T2.2 Build enemy and wave presets
      T2.3 Balance quick pass
      T2.4 Phase flow & ritual systems
    T3 Player Feedback & UX
      T3.1 Ship HUD essentials
      T3.2 Tutorial and alerts
      T3.3 Quick juice pass
      T3.4 Settings toggle for card mode
      T3.5 Cultural environment pass
    T4 Stability & QA
      T4.1 Manual smoke checklist
      T4.2 Automated sanity tests
      T4.3 Bug triage window
    T5 Submission Package
      T5.1 Build and package
      T5.2 Marketing kit
      T5.3 Submission paperwork
```



## Task Details

- [[T0 Scope & Schedule]]
  - Goal:: Lock a week-long solo roadmap for the contest build.
  - Due:: 2025-11-01 (D1)
  - Notes:: 공모전 제출 마감은 2025-11-07(금) 밤까지.
  - Contains::
    - [[T0.1 Confirm MVP feature list]]
      - Goal:: 최소 기능 범위를 문서화(보드 1종, 플레이어 덱 30장, 적 덱 15장, 적 3종, 3웨이브).
      - Due:: 2025-10-31 (D0)
      - Notes:: 현재 리소스(아트/사운드) 재사용 여부 명시.
    - [[T0.2 Build one-week calendar]]
      - Goal:: 2025-11-01~2025-11-07 일일 목표와 버퍼를 정리.
      - Due:: 2025-10-31 (D0)
      - Notes:: 주말 작업 스케줄과 휴식 시간 포함.
    - [[T0.3 Risk list & contingency]]
      - Goal:: 상위 3개 리스크(기술·컨텐츠·심사요건)와 완화 계획 작성.
      - Due:: 2025-11-01 (D1)
      - Notes:: 리스크 상태는 매일 스탠드업에서 갱신.

- [[T1 Core Loop MVP]]
  - Goal:: 카드 사용 → 보드 반영 → 적 웨이브 진행의 핵심 루프 완성.
  - Due:: 2025-11-03 (D4)
  - Notes:: 시스템 안정화를 위해 플레이어 측 입력 경로 최소화.
  - Contains::
    - [[T1.1 Finalize board layout baseline]]
      - Goal:: 1개의 ScriptableObject 보드 레이아웃과 슬롯 데이터 확정.
      - Due:: 2025-11-01 (D1)
      - Notes:: 기존 자산 재사용, 좌표 기반 접근 제공.
    - [[T1.2 Implement enemy wave driver]]
      - Goal:: Update 혹은 Coroutine 기반 웨이브 스케줄러 최소 동작 구현.
      - Due:: 2025-11-02 (D2)
      - Notes:: 타임스케일 1.0 고정, 추후 확장은 백로그.
    - [[T1.3 Wire card effect execution]]
      - Goal:: 플레이어 덱 30장과 적 덱 15장의 카드 데이터를 실행해 보드/자원에 반영하는 파이프라인 구성.
      - Due:: 2025-11-02 (D3)
      - Notes:: 카드 드로우, 유닛 카드 라인 배치, 카드 사용과 같은 상호작용을 자동 훅과 수동 입력 모두 지원.
    - [[T1.4 Implement card control modes]]
      - Goal:: 카드 상호작용(드로우·라인배치·카드 사용)을 자동/수동 모드로 전환할 수 있는 런타임 플래그와 상태 머신 구현.
      - Due:: 2025-11-03 (D4)
      - Notes:: 모드 변경 시 진행 중인 카드 행동을 안전하게 정리하고 HUD 이벤트와 동기화.

    - [[T1.5 Resource systems]]
      - Goal:: 신앙, 용혼 게이지, 성지 무결성 자원을 구현하고 게임 루프와 HUD에 연결.
      - Due:: 2025-11-02 (D3)
      - Notes:: 상승/감소 조건과 승패 조건을 코드화하고 HUD/알림에 반영.

- [[T2 Content Lock]]
  - Goal:: 심사용 카드·적·웨이브 구성을 확정하고 밸런스 1차 조정.
  - Due:: 2025-11-04 (D5)
  - Notes:: 신규 자산 제작은 금지, 기존 리소스만 다듬기.
  - Contains::
    - [[T2.1 Author minimal card set]]
      - Goal:: 플레이어 덱 30장과 이벤트 2개, 적 덱 15장 카드 데이터를 입력하고 텍스트/설화를 정리.
      - Due:: 2025-11-03 (D4)
      - Notes:: 카드 효과는 범용 EffectResolver로 제한하며 자동/수동 시나리오(드로우·라인배치·사용) 예시 포함.
    - [[T2.2 Build enemy and wave presets]]
      - Goal:: 적 3종과 3웨이브 프리셋 ScriptableObject 작성.
      - Due:: 2025-11-03 (D4)
      - Notes:: 난이도 태그와 권장 파워레벨 메모 추가.
    - [[T2.3 Balance quick pass]]
      - Goal:: 3회 플레이 테스트 후 수치 조정 로그 남기기.
      - Due:: 2025-11-04 (D5)
      - Notes:: 자동/수동 모두에서 체감 난이도를 기록.

- [[T3 Player Feedback & UX]]
  - Goal:: 플레이어가 상황을 이해하고 반응할 수 있는 최소 UI/피드백 제공.
  - Due:: 2025-11-05 (D6)
  - Notes:: HUD는 PC 16:9 해상도 기준으로만 검증.
  - Contains::
    - [[T3.1 Ship HUD essentials]]
      - Goal:: 체력, 자원, 현재 웨이브 정보를 표시하는 HUD 구성요소.
      - Due:: 2025-11-04 (D5)
      - Notes:: BoardLayoutManager 데이터 구독 기반.
    - [[T3.2 Tutorial and alerts]]
      - Goal:: 첫 진입용 3단계 오버레이와 알림 토스트 1종.
      - Due:: 2025-11-05 (D6)
      - Notes:: 텍스트는 영어/한국어 중 선택 하나로 고정하며 자동/수동 카드 조작 예시(드로우·라인배치·사용)를 안내.
    - [[T3.3 Quick juice pass]]
      - Goal:: 핵심 이벤트 3곳(카드 사용, 적 스폰, 승리) SFX/시각효과 추가.
      - Due:: 2025-11-05 (D6)
      - Notes:: 무료 라이선스 사운드 사용 시 출처 메모.
    - [[T3.4 Settings toggle for card mode]]
      - Goal:: 옵션 메뉴(UI)에서 자동/수동 모드를 선택하고 저장하는 토글 구현.
      - Due:: 2025-11-05 (D6)
      - Notes:: PlayerPrefs 또는 간단한 JSON 저장, HUD에 현재 모드 배지 표시, 설명에 카드 드로우/라인배치/사용 사례 명시.

- [[T4 Stability & QA]]
  - Goal:: 크래시와 치명적 버그를 제거하고 제출 가능한 품질 확보.
  - Due:: 2025-11-06 (D7)
  - Notes:: 자동/수동 두 모드 모두로 테스트 시나리오 수행.
  - Contains::
    - [[T4.1 Manual smoke checklist]]
      - Goal:: 플레이 세션 3단계(시작-중반-엔딩) 수동 체크리스트 작성 및 수행.
      - Due:: 2025-11-06 (D7)
      - Notes:: 각 모드별 카드 드로우/라인배치/사용 성공 조건과 회귀 체크 포함.
    - [[T4.2 Automated sanity tests]]
      - Goal:: 보드 로드, 카드 효과 실행 2가지 편집 모드 테스트 자동화.
      - Due:: 2025-11-06 (D7)
      - Notes:: 테스트 파이프라인에 모드 전환 스텝과 대표 카드 상호작용(드로우·라인배치·사용) 시뮬레이션 추가, PlayMode 테스트는 시간 부족 시 생략 가능 메모 남김.
    - [[T4.3 Bug triage window]]
      - Goal:: 남은 버그를 심각도 기준 정렬하고 4시간 고정 타임박스 처리.
      - Due:: 2025-11-06 (D7)
      - Notes:: 미해결 버그는 제출 노트에 Disclosure.

- [[T5 Submission Package]]
  - Goal:: 빌드, 프로모션 자료, 제출 서류를 마감 전에 준비.
  - Due:: 2025-11-07 (D8)
  - Notes:: 제출 직전 1회 최종 리허설 포함.
  - Contains::
    - [[T5.1 Build and package]]
      - Goal:: Windows 독립 실행 빌드와 Itch.io 업로드 패키지 생성.
      - Due:: 2025-11-07 (D8) 오전
      - Notes:: 빌드 옵션, Unity 버전, 커맨드 기록.
    - [[T5.2 Marketing kit]]
      - Goal:: 스크린샷 4장, 30초 플레이 GIF/클립, 간략 소개문 작성.
      - Due:: 2025-11-07 (D8) 오후
      - Notes:: 텍스트 교정과 해시태그 초안 포함, 자동/수동 카드 모드 특징 강조.
    - [[T5.3 Submission paperwork]]
      - Goal:: 공모전 제출 양식 작성, README/설치 안내 동봉.
      - Due:: 2025-11-07 (D8) 마감 전
      - Notes:: 제출 체크리스트 복사본을 저장.

## Next References
- 후속 작업 노트: [[Defenders_of_the_Dragon_King_Coding_Tasks]].
- QA 로그와 테스트 결과는 [[T4.1 Manual smoke checklist]] 및 [[T4.2 Automated sanity tests]] 노트에 누적하세요.
- 이전 대규모 백로그는 `Tasks/_archive/` 디렉터리에 보관되어 있습니다.
