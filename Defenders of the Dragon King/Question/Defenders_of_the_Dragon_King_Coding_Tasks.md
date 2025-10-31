# 《용의 수호: 문무왕의 부활》 개발 태스크 가이드

tags: [project/defenders-core, status/active]

updated: 2025-10-31

owner: core-systems

obsidian-link: [[Defenders_of_the_Dragon_King_Concept]]

---

> 목적: 1주 마감 공모전 빌드에 필요한 모든 작업을 정리하고, 각 태스크의 산출물·의존성·검증 항목을 명확히 문서화한다.

## 일정 요약 (2025-10-31 ~ 11-07)

| 날짜 | 메인 목표 | 관련 Task |
| --- | --- | --- |
| 10-31 (D0) | 범위 확정, 일정·리스크 정리 | T0.1, T0.2, T0.3 |
| 11-01 (D1) | 보드 레이아웃, 자원 기초 | T1.1, T1.5 (초안) |
| 11-02 (D2) | 웨이브 드라이버, 카드 실행 | T1.2, T1.3, T1.4 |
| 11-03 (D3) | 카드/적 데이터 대량 입력 | T2.1, T2.2, T2.4 |
| 11-04 (D4) | 밸런스 패스 및 HUD MVP | T2.3, T3.1 |
| 11-05 (D5) | UX/튜토리얼/문화유산 반영 | T3.2, T3.3, T3.4, T3.5 |
| 11-06 (D6) | QA 수동·자동 테스트, 버그 정리 | T4.1, T4.2, T4.3 |
| 11-07 (D7) | 빌드/마케팅/제출 완료 | T5.1, T5.2, T5.3 |

---

## T0. 범위 및 일정 고정

### T0.1 Confirm MVP feature list
- **산출물**: `docs/mvp_feature_checklist.md`
- **핵심 내용**: 1×5 보드, 플레이어 덱 30장, 적 덱 15장, 3웨이브, Alt 툴팁 설화 목록.
- **검증**: 태스크 리스트와 상충되는 범위 없음, 백업 범위(Risk R2) 정의.

### T0.2 Build one-week calendar
- **산출물**: `docs/schedule_2025-11-01~11-07.md`
- **핵심 내용**: 일별 목표/버퍼, QA/빌드 마감 시간.
- **검증**: 일정 변경 시 문서 갱신 로그 남김.

### T0.3 Risk list & contingency
- **산출물**: `docs/risk_register.md`
- **핵심 내용**: R1(카드 모드 충돌), R2(콘텐츠 부족), R3(제출 실패), R4(저작권) 대응.
- **검증**: 일일 스탠드업 기록에 상태 갱신.

---

## T1. 코어 루프 MVP

| 하위 태스크 | 요약 |
| --- | --- |
| **T1.1 Finalize board layout baseline** | `BoardLayoutAsset`, 슬롯 메타, 디버그 뷰. |
| **T1.2 Implement enemy wave driver** | `EnemyWaveScheduler` Coroutine, 웨이브 템포 훅. |
| **T1.3 Wire card effect execution** | 플레이어 30장/적 15장 카드 실행 파이프라인, 실패 처리 로그. |
| **T1.4 Implement card control modes** | Auto/Manual 전환 서비스, 안전 중단, HUD 배지 API. |
| **T1.5 Resource systems** | 신앙·용혼·성지 무결성 자원 모델, HUD/알림, 승패 조건 연동. |

**검증 체크리스트**
- 3가지 카드 상호작용(드로우/라인배치/즉시 사용)이 두 모드에서 동일하게 작동.
- 자원 임계치(신앙 0, 용혼 100%)에서 조건부 승패가 발동.
- 웨이브 스케줄러/자원/카드 이벤트가 HUD에 실시간 반영.

---

## T2. 콘텐츠 잠금 (Decks & Waves)

| 하위 태스크 | 요약 |
| --- | --- |
| **T2.1 Author minimal card set** | 플레이어 덱 30장 + 이벤트 2개, 적 덱 15장, Alt 툴팁 설화 메타. |
| **T2.2 Build enemy and wave presets** | 적 3종, 웨이브 프리셋 3개, 웨이브별 적 카드 매핑. |
| **T2.3 Balance quick pass** | 자동/수동 3회 플레이 로그, 덱 소진/재활용 체크. |
| **T2.4 Phase flow & ritual systems** | 준비→공세→의식 단계 컨트롤러 및 UI 안내. |

**검증 체크리스트**
- 카드/적 데이터가 `Assets/DataContest/` 구조에 정리, README에 설화 출처 명시.
- 웨이브 시뮬레이션 6~8 라운드에서 단계 전환과 자원 변화가 정상.
- 밸런스 노트(`docs/balance-notes.md`)에 모든 조정 내역 기록.

---

## T3. 플레이어 피드백 & UX

| 하위 태스크 | 요약 |
| --- | --- |
| **T3.1 Ship HUD essentials** | HUD(체력/자원/웨이브/모드), 카드 Hover 확대, Alt 툴팁 패널. |
| **T3.2 Tutorial and alerts** | 3단계 튜토리얼, 모드/Alt 툴팁 안내, Alert 토스트. |
| **T3.3 Quick juice pass** | 카드/웨이브/승리 SFX·VFX, 모드 전환 애니메이션. |
| **T3.4 Settings toggle for card mode** | 옵션 토글, PlayerPrefs 저장, HUD 연동. |
| **T3.5 Cultural environment pass** | 감은사·이견대·대왕암 오브젝트/툴팁/문서 반영. |

**검증 체크리스트**
- Alt 키 툴팁에 한국 설화 설명·이미지 표시, 마우스 Hover 확대 동작.
- 튜토리얼에서 카드 흐름과 모드 전환이 모두 안내되고 스킵 플래그 저장.
- README/마케팅 문서에서 주요 문화유산 소개.

---

## T4. 안정화 & QA

| 하위 태스크 | 요약 |
| --- | --- |
| **T4.1 Manual smoke checklist** | 자동/수동/전환 3회 수동 테스트, Alt 툴팁 확인. |
| **T4.2 Automated sanity tests** | 편집 모드 테스트, 모드 전환·Alt 툴팁 검증, 스크립트 실행. |
| **T4.3 Bug triage window** | 4시간 타임박스, Severity 분류, Disclosure 작성. |

**검증 체크리스트**
- `docs/qa/manual_smoke.md`, `scripts/run_editor_tests.sh` 작성 및 로그 저장.
- 크리티컬 이슈 해소, 미해결 이슈 Disclosure 존재.

---

## T5. 제출 패키지

| 하위 태스크 | 요약 |
| --- | --- |
| **T5.1 Build and package** | Windows 빌드/리허설, Itch.io 패키지, 자동/수동 체크. |
| **T5.2 Marketing kit** | 스크린샷(모드/툴팁 포함), 30초 영상, 한국 설화 소개문. |
| **T5.3 Submission paperwork** | 제출 양식, README, 체크리스트, 증빙 저장. |

**검증 체크리스트**
- 빌드 실행 테스트(자동/수동/전환) 통과.
- 프로모션 자료에 카드 모드/설화 소개 포함.
- 제출 체크리스트 완료, 증빙 로그 보관.

---

## 의존성 및 도메인 노트

- `T1.5`와 `T2.4`는 서로 연동되므로 인터페이스 정의 후 병행 구현 권장.
- Alt 툴팁 콘텐츠는 `cards/README.md`와 튜토리얼 스크립트에서 동일하게 유지.
- QA 산출물(`docs/qa/`, `assets/logs/`)은 T5 제출 문서에 링크.

## 후속 백로그 (공모전 이후)

- 전시 모드(키오스크/태블릿) 입력 체계.
- 고급 난이도 커브, 보스 멀티페이즈 설계.
- 추가 문화유산 카드/사건(포항 영일만, 눌지왕 설화 등).

