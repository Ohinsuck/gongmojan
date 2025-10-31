# T1 Core Loop MVP

## Goal
카드 사용 → 보드 반영 → 적 웨이브 진행의 핵심 루프 완성.

## Due
2025-11-03 (D4)

-## Summary
- 보드 레이아웃과 슬롯 메타데이터를 확정하여 카드 라인 배치에 필요한 좌표/속성을 준비했습니다([[T1.1 Finalize board layout baseline]]).
- 웨이브 스케줄러가 적 소환을 주도하며 자동/수동 카드 모드에 따른 템포 훅을 노출합니다([[T1.2 Implement enemy wave driver]]).
- 플레이어 덱 30장과 적 덱 15장의 카드 실행 파이프라인을 연결하고 HUD/로그에 반영합니다([[T1.3 Wire card effect execution]]).
- 카드 컨트롤 모드 전환 서비스와 안전 중단 로직, HUD 배지 연동을 구현하여 플레이어가 자동/수동을 선택할 수 있습니다([[T1.4 Implement card control modes]]).
- 신앙/용혼/성지 무결성 자원을 구현해 게임 루프와 승패 조건, HUD에 연결합니다([[T1.5 Resource systems]]).

## Notes
- 시스템 안정화를 위해 플레이어 측 입력 경로 최소화.
- 각 하위 작업 결과물은 `Assets/DataContest/`와 `Scripts/Gameplay/Cards` 폴더에 정리하고, 실행 로그는 QA 노트에서 참조합니다.

## Children
- [[T1.1 Finalize board layout baseline]]
- [[T1.2 Implement enemy wave driver]]
- [[T1.3 Wire card effect execution]]
- [[T1.4 Implement card control modes]]
- [[T1.5 Resource systems]]

## Hub
- [[Task hab]]
