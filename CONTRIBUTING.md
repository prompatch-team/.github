# 함께 개발하는 법

[prompatch-check의 CLAUDE.md](https://github.com/prompatch-team/prompatch-check/blob/main/CLAUDE.md)에 있는 규칙을 사람이 읽기 좋게 옮긴 것이에요. 둘이 다르면 CLAUDE.md가 맞아요.

## 영역

- 내 영역 폴더(`ai/`, `be/`, `fe/`, `criteria/`) 안에서만 작업해요. 다른 영역 폴더는 읽기만 해요.
- `contracts/`의 스키마와 예시는 그 연결의 owner만 고쳐요. owner가 아니면 무엇을 바꾸면 좋을지 제안만 해요.
  - 연결 ① 조건 목록: hoon5198
  - 연결 ② 점검 요청·결과: gimg72407-alt
  - 연결 ④ 초안 요청·결과, 연결 ⑥ 가설 요청·결과: kartee-dev
- 앞 영역이 아직 없으면 `contracts/*.example.json`을 대신 써요. 다른 영역의 코드를 대신 만들지 않아요.
- 내보내는 JSON은 `python contracts/validate.py <종류> <파일>`로 확인해요.

## 이슈, 커밋, PR

- 이슈의 "다 된 기준"을 끝내는 데 필요한 만큼만 만들어요.
- 커밋 메시지와 PR은 한국어로 써요.
- PR 본문에 `Closes #이슈번호`를 넣어요.
- 내 영역에서 정한 기술과 실행 방법은 그 폴더 README에 적어요.

## 브랜치

CLAUDE.md에는 브랜치 규칙이 없어요. 브랜치 이름과 처음 시작하는 명령은 [prompatch-check README](https://github.com/prompatch-team/prompatch-check/blob/main/README.md)의 "처음 시작하기"에 있어요.

## 공개 저장소

- API 키, 토큰, 웹훅 주소는 코드와 커밋에 넣지 않아요. `.env`에서 읽고, 새 변수는 `.env.example`에 이름만 더해요.
- 실제 가이드·원고, 블로그 주소, 사람 이름을 파일에 넣지 않아요. 테스트에는 `samples/`만 써요.

키가 샜을 때는 [SECURITY.md](SECURITY.md)를 따라요.
