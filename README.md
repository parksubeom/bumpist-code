<h1 align="center"><img src="./assets/banner.svg" alt="bumpist-code" width="100%"></h1>

<p align="center">
  <a href="https://github.com/parksubeom/bumpist-code/actions/workflows/ci.yml"><img alt="CI 상태" src="https://img.shields.io/github/actions/workflow/status/parksubeom/bumpist-code/ci.yml?branch=main&style=flat-square&label=CI"></a>
  <a href="https://www.npmjs.com/package/bumpist-code"><img alt="npm 버전" src="https://img.shields.io/npm/v/bumpist-code?style=flat-square&color=4F46E5&label=npm"></a>
  <img alt="Vue, React, Next.js 지원" src="https://img.shields.io/badge/Vue%20%C2%B7%20React%20%C2%B7%20Next.js-3%20tracks-555555?style=flat-square">
</p>

Claude Code가 작업 전에 읽는 프론트엔드 규칙과 스킬이에요. 프로젝트에 한 번 넣어 두면 Claude Code가 매번 같은 방식으로 폴더를 나누고 컴포넌트와 테스트를 써요. Vue, React, Next.js 프로젝트에서 써요.

[개발이 처음이라면 쉬운 설명부터](./비개발자-가이드.md) · [English](./README.en.md) · [용어집](./glossary.md)

> [!NOTE]
> npm 최신 버전은 0.6.0이에요. 공통 규칙 문서 13개와 프레임워크별 규칙, 스킬 14개가 들어 있어요.

## 써 보기

프로젝트 폴더에서 [Claude Code](https://claude.com/claude-code)를 열고 이렇게 말해요.

```
npx bumpist-code@latest init 을 실행해서 규칙을 설치해 줘
```

터미널에서 직접 실행해도 돼요. Node 18 이상이 필요해요.

```sh
npx bumpist-code@latest init
```

프레임워크는 `package.json`을 보고 알아서 골라요. 빈 폴더에서 새로 시작한다면 `init next`처럼 프레임워크를 적고, Claude Code에 "새 프로젝트 셋업해 줘"라고 말해요.

## 이렇게 말하면 돼요

| 이렇게 말하면 | Claude Code가 하는 일 |
| --- | --- |
| "이 기능 계획부터 잡아 줘" | 무엇을 원하는지 묻고 단계별 계획을 세워 확인받아요 |
| "회원 목록 화면 추가해 줘" | 정해진 폴더 구조로 화면, 데이터, API 코드의 뼈대를 만들어요 |
| "이 Figma 화면 구현해 줘" | Figma 디자인을 디자인 토큰과 규칙에 맞춰 코드로 옮겨요 |
| "테스트 붙여 줘" | 알맞은 종류의 테스트를 골라 써요 |
| "이게 안 돼요" | 문제를 재현하고 원인을 찾아 고친 뒤, 다시 생기지 않게 테스트를 더해요 |
| "커밋 정리해 줘" | 검사를 돌리고 규칙에 맞는 커밋 메시지를 써요 |

스킬 14개 전체는 [자세한 설명](docs/reference.md#말로-시키면-되는-스킬)에 있어요.

## 알아 둘 것

- 규칙은 내 프로젝트로 복사돼요. 최신 규칙이 필요하면 `init`을 다시 실행해요.
- 설치된 `.claude/` 폴더와 `CLAUDE.md`를 커밋해 두면 팀원도 같은 규칙을 써요.
- 맞지 않으면 `.claude/` 폴더의 파일을 지우면 돼요.

## 맞지 않는 경우

- Claude Code를 쓰지 않아요.
- Angular, Svelte, Solid를 써요.
- 팀에 이미 정해진 표준이 있어요.

## 더 알아보기

- [자세한 설명](docs/reference.md): 설치하면 생기는 파일, 팀과 함께 쓰기, 스킬 14개, 규칙 목록과 번호, 디자인 기준, 스택, 버전 관리
- 아이디어 한 줄부터 서비스를 만들고 싶다면 [bumpist-agents](https://github.com/parksubeom/bumpist-agents)를 쓰세요. 이 규칙을 설치하고 그대로 코드를 써요. 자세한 연결은 [Bumpist 파이프라인에서](docs/reference.md#bumpist-파이프라인에서)를 보세요.
- 규칙 아이디어나 버그는 [이슈](https://github.com/parksubeom/bumpist-code/issues)로 알려 주세요. 기여 방법은 [CONTRIBUTING.md](./CONTRIBUTING.md)에 있어요.

| 다른 Bumpist 저장소 | 들어 있는 것 |
| --- | --- |
| [bumpist-agents](https://github.com/parksubeom/bumpist-agents) | 아이디어 한 줄을 Next.js 서비스로 만드는 Claude Code 플러그인 |
| [bumpist-design](https://github.com/parksubeom/bumpist-design) | 색, 간격 같은 디자인 값과 버튼 같은 부품 |
| [bumpist-ship](https://github.com/parksubeom/bumpist-ship) | 저장소에 자동 검사와 배포를 붙이는 설정 |
| [claude-distill](https://github.com/parksubeom/claude-distill) | Claude Code가 작업하며 알게 된 것과 함정을 기록하는 훅 |

저장소 여러 개에 걸친 결정 기록은 [docs/suite](./docs/suite/README.md)에 있어요.

## 라이선스

MIT
