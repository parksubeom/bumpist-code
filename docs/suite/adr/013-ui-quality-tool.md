# ADR-013. 화면 품질 도구

- 상태: 제안
- 날짜: 2026-12-13
- 범위: Bumpist Suite 전체

## 결정

화면을 설계하고 다듬고 검사할 때 [impeccable](https://impeccable.style)(Claude Code 플러그인, Apache-2.0)을 쓴다. 색·글꼴·모서리는 bumpist-design이 정하고 `DESIGN.md`로 넘기며, impeccable은 그 안에서만 움직인다. critique 점수는 C5 `visual-qa`로 보고하고 ADR-012를 따른다. 설치는 사람이 user 범위로 하고, 없으면 bumpist-code 규칙만으로 진행한다.

## 이유

토큰 관문은 색 대비만 보장하고 화면 구성, 빈 화면과 오류 상태, 화면의 문장은 보지 않는다. subeom.dev 작업에 써 본 도구다.

## 고려한 대안

직접 쓴 디자인 검토 프롬프트: 기준이 흔들리고 따로 관리해야 함. bumpist-agents에 포함: 라이선스상 가능하지만 업데이트를 따라가기 어려움.
