# PromPatch

체험단 블로거가 원고를 내기 전에, 광고주 가이드의 조건을 지켰는지 조건별 숫자와 원문 위치로 보여 주는 서비스를 만들어요.
셀 수 있는 조건(글자 수, 키워드 횟수, 사진 수 등)은 코드로 세고, AI는 가이드에서 조건을 뽑는 일처럼 정해 둔 곳에만 써요.
점검 결과는 참고용이며 노출·법규 준수를 보장하지 않아요.

## 저장소

- [prompatch-check](https://github.com/prompatch-team/prompatch-check): 제품. 코드, 테스트, 문서, 이슈가 있어요.
- [prompatch-common](https://github.com/prompatch-team/prompatch-common): 예전에 제품 이슈를 두던 곳. 닫힌 이슈 기록만 남아 있어요.

## 먼저 볼 문서

- [한눈에 보기](https://github.com/prompatch-team/prompatch-check/blob/main/docs/overview.md): 문제, 사용 흐름, 결정과 이유, 지금 상태
- [기능 목록](https://github.com/prompatch-team/prompatch-check/blob/main/docs/features/README.md): 기능마다 상태, owner, 관련 이슈와 PR

## 팀 역할

- kartee-dev (팀장): 기획 전체와 핵심 흐름 구현, 결정과 리뷰
- hoon5198 (AI): 가이드에서 조건 뽑기
- donghwan2928-ops (BE·배포): 세기 첫 판과 서버 배포
- gimg72407-alt (FE): 붙여넣기 화면과 결과 화면

누가 무엇을 했는지는 [한눈에 보기](https://github.com/prompatch-team/prompatch-check/blob/main/docs/overview.md)의 "팀 역할"에 PR 번호와 함께 있어요.
