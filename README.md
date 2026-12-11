# term-hierarchy

> 7. AI 서비스 백엔드 개발 수업 중 만든 용어 계층도 모음 · 2026-11-20 ~ 12-03
> 웹에서 보기: https://y1oo5b-lrnng.github.io/term-hierarchy/

- 수업에서 나온 용어를 포함 관계(종류)와 구성 관계(구성 요소)로 한 장에 정리한 HTML.
- 단어에 커서를 올리면 정의가 나오고, 빨간 물결 밑줄 단어를 누르면 그 단어 위치로 이동함.
- 다른 주제로 새 계층도를 만들 때 같은 규칙을 쓰려고 작성 규칙 문서도 함께 둠.

## 계층도

| 계층도 | GitHub Pages | claude.ai 아티팩트 | 관련 저장소 |
|---|---|---|---|
| 객체지향 용어 계층도(Python ver.) | [oop.html](https://y1oo5b-lrnng.github.io/term-hierarchy/oop.html) | [링크](https://claude.ai/artifact/9od78VdbV97qNqizGM9MyQ) | [python-oop](https://github.com/Y1OO5B-Lrnng/python-oop) |
| 네트워크 프로그래밍 용어 계층도(Python ver.) | [network.html](https://y1oo5b-lrnng.github.io/term-hierarchy/network.html) | [링크](https://claude.ai/artifact/AeQQ6CKYvNA6ebjctjrMmx) | [socket-programming](https://github.com/Y1OO5B-Lrnng/socket-programming) |
| web API backend 용어 계층도(Python ver.) | [web-api-backend.html](https://y1oo5b-lrnng.github.io/term-hierarchy/web-api-backend.html) | [링크](https://claude.ai/artifact/NGH1hQfe4Hz85TfHEHD6Qg) | [fastapi-basics](https://github.com/Y1OO5B-Lrnng/fastapi-basics), [fastapi-mysql-crud](https://github.com/Y1OO5B-Lrnng/fastapi-mysql-crud), [orm-sqlalchemy](https://github.com/Y1OO5B-Lrnng/orm-sqlalchemy), [web-authentication](https://github.com/Y1OO5B-Lrnng/web-authentication), [concurrency-async](https://github.com/Y1OO5B-Lrnng/concurrency-async) |
| LLM app 용어 계층도(Python ver.) | [llm-app.html](https://y1oo5b-lrnng.github.io/term-hierarchy/llm-app.html) | [링크](https://claude.ai/artifact/WhCAywpafHQLphgXHpJyP8) | [llm-langchain-apps](https://github.com/Y1OO5B-Lrnng/llm-langchain-apps) |
| C · C++ · Java · Python 탄생 계보 | [language-family.html](https://y1oo5b-lrnng.github.io/term-hierarchy/language-family.html) | 없음 | [python-oop](https://github.com/Y1OO5B-Lrnng/python-oop) |

- GitHub Pages는 이 저장소의 파일을 그대로 보여 줌. claude.ai 아티팩트는 따로 올린 사본이라 저장소를 고쳐도 저절로 바뀌지 않음.
- 계층도 위쪽 「다른 계층도」 링크는 같은 사이트 안의 파일을 가리킴.

## 파일 구성

| 파일 | 내용 |
|---|---|
| `index.html` | Pages 첫 화면. 계층도 목록 |
| `oop.html`, `network.html`, `web-api-backend.html`, `llm-app.html` | 용어 계층도. 파일 하나에 CSS와 JavaScript가 다 들어 있어 내려받아 바로 열어도 됨 |
| `language-family.html` | 객체지향 수업 때 Python이 어느 언어에서 왔는지 따라가 본 계보도 |
| `writing-rules.md` | 계층도 작성 규칙. 배치, 색, 용어 표기, 정의 문장 쓰는 법 |
| `.nojekyll` | GitHub Pages가 Jekyll 변환 없이 파일을 그대로 내보내게 함 |

## 새 계층도 만드는 법

- 기존 계층도 HTML 하나를 복사해 용어 데이터(`SECTIONS`, `T`, `INC`, `COMP`, `REL`, `LAYOUT`)만 바꿈. 자세한 규칙은 [writing-rules.md](writing-rules.md).
- 파일 이름은 영어로 짓고(`database.html` 같은 식) `index.html` 목록과 각 계층도의 「다른 계층도」 링크에 추가함.
