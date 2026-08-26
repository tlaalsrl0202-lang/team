\# 프로젝트 규칙



\## 커밋

\- 형식: `<type>: <설명>`

\- type: feat / fix / docs / style / refactor / chore

\- 설명은 한국어 명령형, 50자 이내

\- 성격이 다른 변경은 커밋을 분리할 것

\- 예) `docs: 프로필 README에 기술 스택 섹션 추가`



\## 브랜치

\- 형식: `feature/기능명`, `fix/버그명`, `docs/문서명`

\- `main`에 직접 커밋·푸시 금지



\## PR

\- 제목은 커밋 메시지 규칙과 동일

\- 본문에 `## 변경 내용`, `## 확인 방법` 섹션 포함


\## 담당 영역

\- 팀장(심민기): `index.html` 뼈대, `css/base.css`,`README.md`

\- 주수빈: `#hero`, `#about` 블록, `css/hero.css`

\- 손혜은: `#members`, `#contact` 블록, `css/members.css`, `css/contact.css`

\- 다른 사람 담당 파일은 절대 수정하지 말 것


\## 금지 사항

\- `.env`, API 키, 토큰, 개인 연락처를 커밋하지 말 것

\- 커밋 전 반드시 `git status`로 변경 파일 확인

\- 내가 승인하기 전에 `git push` 하지 말 것



\## 대화

\- 답변은 한국어로 할 것

\- 실행 전에 무엇을 할지 먼저 한 줄로 알려줄 것


# 팀 프로젝트 규칙

## 담당 영역 (다른 사람 파일 수정 금지)
- 팀장: index.html 뼈대, css/base.css
- A: #hero, #about 블록 / css/hero.css
- B: #members 블록 / css/members.css
- C: #contact 블록 / css/contact.css, README.md

## 브랜치
- 형식: `feat/이름-작업`
- main에 직접 커밋·푸시 금지

## PR
- 본문에 `## 변경 내용`, `## 확인 방법` 포함
- 병합은 팀장이 한다
