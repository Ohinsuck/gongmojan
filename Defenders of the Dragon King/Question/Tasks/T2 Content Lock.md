# T2 Content Lock

## Goal
심사용 카드·적·웨이브 구성을 확정하고 밸런스 1차 조정.

## Due
2025-11-04 (D5)

## Summary
- 플레이어 덱 30장과 적 덱 15장, 이벤트 2개를 작성하여 카드 드로우·라인배치·사용 상호작용과 자동/수동 모드 모두를 검증하고, 각 카드에 한국 설화 기반 Alt 툴팁 정보를 추가했습니다([[T2.1 Author minimal card set]]).
- 적 3종과 웨이브 프리셋 3개를 ScriptableObject로 정리하고, 웨이브별 테스트 포인트와 적 덱 매핑을 명시했습니다([[T2.2 Build enemy and wave presets]]).
- 준비→공세→의식 단계의 라운드 구조와 용혼 의식 진행을 구현하기 위한 작업을 포함했습니다([[T2.4 Phase flow & ritual systems]]).
- 자동/수동 모드 각각에서 최소 3회 플레이 테스트를 수행하고 밸런스 조정 로그를 기록할 계획을 세웠습니다([[T2.3 Balance quick pass]]).

## Notes
- 신규 자산 제작은 금지, 기존 리소스만 다듬기.
- 데이터 파일은 `Assets/DataContest/` 계층에 저장하고, README/로그 문서는 `docs/` 및 `assets/logs/`에서 관리합니다.

## Children
- [[T2.1 Author minimal card set]]
- [[T2.2 Build enemy and wave presets]]
- [[T2.3 Balance quick pass]]
- [[T2.4 Phase flow & ritual systems]]

## Hub
- [[Task hab]]
