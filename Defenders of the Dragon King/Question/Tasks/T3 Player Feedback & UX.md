# T3 Player Feedback & UX

## Goal
플레이어가 상황을 이해하고 반응할 수 있는 최소 UI/피드백 제공.

## Due
2025-11-05 (D6)

## Summary
- HUD에 체력/자원/웨이브 정보와 카드 모드 배지를 추가하고, 카드 Hover 확대 및 Alt 툴팁 노출을 구현합니다([[T3.1 Ship HUD essentials]]).
- 튜토리얼 오버레이와 Alert 토스트로 카드 드로우/라인배치/사용 흐름, 자동/수동 모드 차이, Alt 툴팁 사용법을 안내합니다([[T3.2 Tutorial and alerts]]).
- 전투 핵심 이벤트에 가벼운 SFX/VFX를 추가하여 피드백을 강화하고 모드 전환 애니메이션을 정비했습니다([[T3.3 Quick juice pass]]).
- 감은사·이견대·대왕암 등 문화유산 정보를 카드/툴팁/HUD/문서에 반영합니다([[T3.5 Cultural environment pass]]).
- 옵션 메뉴에서 카드 컨트롤 모드를 전환하고 저장하는 토글을 구현하여 플레이어가 쉽게 모드를 선택할 수 있습니다([[T3.4 Settings toggle for card mode]]).

## Notes
- HUD는 PC 16:9 해상도 기준으로만 검증.
- 모든 UI 변경사항은 `Assets/UIContest/` 및 `Scripts/UI`에 정리하고, 테스트 스크린샷을 `assets/screenshots/`에 남깁니다.

## Children
- [[T3.1 Ship HUD essentials]]
- [[T3.2 Tutorial and alerts]]
- [[T3.3 Quick juice pass]]
- [[T3.4 Settings toggle for card mode]]
- [[T3.5 Cultural environment pass]]

## Hub
- [[Task hab]]
