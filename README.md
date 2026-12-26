<h1 align="center"><img src="./assets/banner.svg" alt="bumpist-code" width="100%"></h1>

<p align="center">
  <a href="https://github.com/parksubeom/bumpist-code/actions/workflows/ci.yml"><img alt="CI 상태" src="https://img.shields.io/github/actions/workflow/status/parksubeom/bumpist-code/ci.yml?branch=main&style=flat-square&label=CI"></a>
  <a href="https://www.npmjs.com/package/bumpist-code"><img alt="npm 버전" src="https://img.shields.io/npm/v/bumpist-code?style=flat-square&color=4F46E5&label=npm"></a>
  <img alt="Vue, React, Next.js 지원" src="https://img.shields.io/badge/Vue%20%C2%B7%20React%20%C2%B7%20Next.js-3%20tracks-555555?style=flat-square">
</p>

<p align="center">
  <a href="#써-보기">써 보기</a> · <a href="#말로-시키면-되는-스킬">스킬</a> · <a href="#규칙-번호">규칙 번호</a> · <a href="#bumpist-파이프라인에서">Bumpist 파이프라인</a> · <a href="#bumpist-저장소">다른 저장소</a>
</p>

Claude Code가 작업 전에 읽는 프론트엔드 규칙과 스킬이에요. `npx bumpist-code init`이 Vue, React, Next.js 프로젝트의 `.claude/`에 규칙 문서와 스킬을 복사하고, Claude Code는 그 규칙대로 폴더를 나누고 컴포넌트와 테스트를 써요.

[개발이 처음이라면 쉬운 설명부터](./비개발자-가이드.md) · [English](./README.en.md) · [용어집](./glossary.md)

> [!NOTE]
> npm 최신 버전은 0.6.0이에요. 공통 규칙 13개, 프레임워크별 규칙, 스킬 14개가 들어 있고, 규칙마다 [번호](#규칙-번호)가 붙어 있어요.

## 만든 이유

Claude Code에 같은 일을 시켜도 폴더 배치, 상태 관리, 테스트 방식이 프로젝트마다 달랐고, 묻지 않은 패키지를 설치하거나 설정을 바꾸기도 했어요. 그래서 기준을 규칙 문서로 적어 Claude Code가 작업 전에 읽게 했어요. 규칙을 외우지 않아도 하고 싶은 일을 말하면 돼요.

## 써 보기

Node 18 이상과 [Claude Code](https://claude.com/claude-code)만 있으면 돼요. 계정이나 서버는 필요 없어요.

```sh
cd 내프로젝트
npx bumpist-code@latest init vue     # vue | react | next (생략하면 package.json에서 자동 감지)
git add .claude docs/ai CLAUDE.md && git commit -m "chore: adopt bumpist-code guide"
```

- `.claude/skills`, `.claude/rules`, `docs/ai`가 복사되고, 받은 버전이 `.claude/.guide-version`에 기록돼요.
- `CLAUDE.md`가 없으면 만들고, 있으면 추가할 줄만 알려 줘요.
- 그다음 Claude Code를 열고 "기능 계획 잡아 줘"라고 말해 보세요.

> [!TIP]
> 빈 폴더에서 새 프로젝트를 세울 때는 `setup-fe-project` 스킬을 써요. `package.json`이 없는 폴더에서 `init`하면 이 스킬도 같이 들어가요. 빈 폴더에서는 프레임워크를 적어야 해요.
>
> ```sh
> npx bumpist-code@latest init next
> ```
>
> 그다음 Claude Code에 "새 프로젝트 셋업해 줘"라고 말하면 pnpm과 Turborepo 모노레포, 검사 도구, 테스트 도구를 세워요. 0.5.1 이하는 이 스킬을 넣지 않으니 0.6.0 이상을 써요.

<details>
<summary>팀원과 함께 쓰고 업데이트하기</summary>

- 팀원은 프로젝트를 `git clone`하기만 하면 돼요. 규칙이 프로젝트에 같이 커밋돼 있어요.
- 최신 규칙은 `npx bumpist-code@latest init <프레임워크>`를 다시 실행해서 받아요. 자동으로 바뀌지는 않아요.
- 버전을 고정하려면 `npx bumpist-code@0.6.0 init vue`처럼 적어요.
- 새 프로젝트를 셋업한 뒤에는 이렇게 확인해요.

  ```sh
  pnpm install && pnpm run lint && pnpm run type-check && pnpm run test && pnpm run build
  ```

</details>

> [!IMPORTANT]
> 규칙은 내 프로젝트로 **복사**돼요. 이 저장소와 이어져 있지 않아서, 받은 시점의 버전이 그대로 남아요. 최신 규칙이 필요하면 `init`을 다시 실행해요.

## 말로 시키면 되는 스킬

규칙을 찾아볼 필요 없이, 하려는 일을 말하면 알맞은 스킬이 붙어요.

- "이 기능 계획부터 잡아 줘": `plan-feature`
- "회원 목록 화면 추가해 줘": `create-slice`
- "테스트 붙여 줘": `write-test`
- "커밋 정리해 줘": `prepare-commit`

<details>
<summary>스킬 14개 모두 보기</summary>

| 이렇게 말하면 | 붙는 스킬 |
| --- | --- |
| "이거 어떻게 시작하지?" | `dev-workflow` |
| "이 기능 계획부터 잡아줘" | `plan-feature` |
| "새 프로젝트 셋업해줘" | `setup-fe-project` |
| "버튼 컴포넌트 만들어줘" | `create-component` |
| "이 Figma 화면 구현해줘" | `implement-from-figma` |
| "회원 목록 화면 추가해줘" | `create-slice` |
| "API 타입 다시 만들어줘" | `gen-api-types` |
| "디자인 토큰 갱신해줘" | `gen-tokens` |
| "테스트 붙여줘" | `write-test` |
| "이게 안 돼요" | `debug-issue` |
| "이 결정 기록해줘" | `create-adr` |
| "변경 사항 리뷰해줘" | `review-changes` |
| "커밋 정리해줘" | `prepare-commit` |
| "PR 올려줘" | `prepare-pr` |

</details>

## 맞지 않는 경우

Claude Code로 Vue, React, Next.js(App Router)와 TypeScript 프론트엔드를 만드는 프로젝트를 위한 것이에요. 이미 코드가 있는 프로젝트에는 문서만 더하니, 맞지 않으면 `.claude/`의 파일을 지우면 돼요.

- Claude Code를 쓰지 않아요.
- Angular, Svelte, Solid를 써요.
- 팀에 이미 정해진 표준이 있어요.
- 새 프로젝트를 세울 때 pnpm, Turborepo, Feature-Sliced Design 조합이 싫다면 `setup-fe-project` 스킬만 쓰지 않으면 돼요.

## 규칙 번호

규칙마다 바뀌지 않는 번호(예: `CORE-001`)가 붙어요. 규칙 문장이 바뀌어도 번호는 그대로라서, 다른 도구가 번호로 규칙을 가리킬 수 있어요. 예를 들어 bumpist-agents의 검사 결과(C5)는 깨진 규칙을 이 번호로 적고, 그걸 모으면 어떤 규칙이 자주 깨지는지 셀 수 있어요.

<details>
<summary>번호는 어떻게 붙고 어디에 모이나요</summary>

번호는 규칙 문서 안에 보이지 않는 주석으로 달려요. 문서를 읽는 사람에게는 달라 보이지 않아요.

```md
<!-- rule: CORE-001 | severity: error | enforce: review -->
- 명시되지 않은 패키지, 설정을 임의로 추가하지 않는다.
```

- `node scripts/build-rules-index.mjs`가 번호를 모아 [`rules.json`](https://parksubeom.github.io/bumpist-code/rules.json)을 만들어요. 다른 도구는 이 파일로 규칙을 읽어요.
- 번호만 고치고 `rules.json`을 다시 만들지 않으면 자동 검사(`rules-index`)가 막아요.
- 지금은 모든 규칙 파일의 규칙 248개에 번호가 붙어 있어요. 새 규칙에 번호를 붙이는 법은 [docs/rule-ids.md](./docs/rule-ids.md)에 있어요.

</details>

<details>
<summary>디자인 기준</summary>

기본 디자인 기준은 [bumpist-design](https://github.com/parksubeom/bumpist-design)의 원칙(UI-003부터 UI-011까지)이에요. [`rules/30-design.md`](./rules/30-design.md)가 그 원칙을 화면 코드에서 지키는 법을 담고 있어요. 칸막이 선 대신 여백으로 나누기, 모서리는 컨트롤과 컨테이너 두 가지만 쓰기, 신호등 색 대신 브랜드 색의 밝기 같은 것들이에요. 모서리 값은 기본이 12·16px이에요. 실제 서비스의 디자인 시스템에서 가져온 테마는 그 서비스의 값을 써요. 디자인 토큰이 있는 프로젝트에서는 언제나 토큰이 최종 기준이에요.

화면을 다듬고 점수를 매기는 도구가 필요하면 [impeccable](https://github.com/pbakaus/impeccable)을 Claude Code 플러그인으로 함께 쓸 수 있어요(`claude plugin marketplace add pbakaus/impeccable`, `claude plugin install impeccable@impeccable`).

</details>

<details>
<summary>버전 관리</summary>

npm에 [semver](https://semver.org/lang/ko/)로 배포해요. 받은 버전은 다시 실행하기 전까지 바뀌지 않아요.

- MAJOR: 규칙 삭제, 이름·경로 변경처럼 깨지는 변경
- MINOR: 새 규칙·스킬 추가, 규칙 보강
- PATCH: 문구, 오타, 작은 수정

지금 프로젝트의 버전은 `cat .claude/.guide-version`으로 볼 수 있어요. 변경 이력은 [CHANGELOG.md](./CHANGELOG.md)에 있어요.

</details>

<details>
<summary>규칙 목록: 공통 13개와 프레임워크별 규칙</summary>

**공통 (`rules/*.md`)**: Vue, React, Next.js 모두에 적용돼요.

| 파일 | 내용 |
| --- | --- |
| `00-core.md` | 스택, 작업 기본 원칙, 명령어 |
| `05-working-with-claude.md` | Claude와 협업하는 법: 범위 확인, 검증, 정직한 보고 |
| `10-guardrails.md` | 임의 생성·변경·삭제 금지선 |
| `15-working-sessions.md` | 작업 세션: 계획 먼저, 맥락 얇게, 자율성과 안전의 균형 |
| `20-project-structure.md` | 모노레포 배치와 FSD 계층 |
| `30-design.md` | 디자인 원칙 UI-003~011: 여백으로 나누기, 모서리 두 가지(기본 12·16px), 신호등 색 금지 |
| `35-accessibility.md` | 접근성: 시맨틱, 키보드, 폼, 모달, 대비 |
| `37-figma-to-code.md` | Figma 디자인을 토큰과 컨벤션에 맞춰 옮기기 |
| `40-api-types.md` | openapi-typescript로 API 타입 만들기 |
| `50-testing-quality.md` | 테스트 3층, 검증 절차, 커밋 훅 |
| `70-git-and-reviews.md` | 브랜치 정책, PR, 코드 리뷰 |
| `80-security-and-secrets.md` | 시크릿, 환경변수, 의존성 보안 |
| `90-ci.md` | 자동 검사 단계 |

**프레임워크별 (`rules/vue/`, `rules/react/`, `rules/next/`)**

| 파일 | Vue | React | Next.js (App Router) |
| --- | --- | --- | --- |
| `code-style.md` | SFC, `interface Props`, cva/cn | 함수 컴포넌트 + 훅, cva/cn | React + 서버/클라이언트 경계 |
| `state-and-data.md` | Pinia + Vue Query | Zustand + React Query | RSC fetch + Query + Server Action |
| `i18n.md` | vue-i18n | react-i18next | next-intl |
| `error-handling.md` | 토스트 규약 | Error Boundary + 토스트 | `error.tsx` 경계 + 토스트 |
| `routing.md` | 없음 | 없음 | App Router 파일 규약 |
| `project-structure.md` | 없음 | 없음 | FSD × `app/` 재조정 |

</details>

<details>
<summary>스택: 세 트랙이 쓰는 기술</summary>

- **공통:** TypeScript strict · TanStack Query · openapi-typescript · Tailwind v4 + cva/cn + 디자인 토큰 · Feature-Sliced Design · pnpm + Turborepo · Vitest + Playwright + Storybook · oxlint + ESLint + Prettier + commitlint + husky
- **Vue:** Vite · Vue Router · Pinia · Vue Query · vue-i18n · @vue/test-utils
- **React:** Vite · React Router · Zustand · React Query · react-i18next · React Testing Library
- **Next.js:** App Router · RSC fetch + Server Action · Zustand · React Query · next-intl · React Testing Library

새 패키지는 임의로 추가하지 않고, 필요성·대안·번들 영향을 밝히고 승인받아요(`rules/10`).

</details>

<details>
<summary>참고 템플릿: <code>docs/ai/</code></summary>

- [`error-toast-template.md`](./docs/ai/error-toast-template.md): API 오류를 토스트로 보여 주는 패턴
- [`pr-review-checklist.md`](./docs/ai/pr-review-checklist.md): PR 본문과 리뷰 체크리스트
- [`ci-workflow-template.md`](./docs/ai/ci-workflow-template.md): pnpm + Turborepo용 GitHub Actions 예시

</details>

## Bumpist 파이프라인에서

[bumpist-agents](https://github.com/parksubeom/bumpist-agents)는 한 줄 아이디어를 Next.js 서비스로 만드는 Claude Code 플러그인이에요. 이 저장소는 그 안에서 이렇게 쓰여요.

- 세팅 단계에서 이 저장소의 Next.js 규칙과 스킬을 서비스 프로젝트의 `.claude/`에 설치해요. 그 뒤의 코드는 이 규칙대로 써요.
- 검사 단계는 깨진 규칙을 [규칙 번호](#규칙-번호)로 적어요.
- 화면 설계 단계에서는 실제 서비스의 디자인 시스템(DESIGN.md)으로 만든 시안 3개를 브라우저에서 보고 하나를 골라요. 고른 시안의 색과 모서리는 [bumpist-design](https://github.com/parksubeom/bumpist-design) 테마가 돼요. 핵심 화면은 [oh-my-design](https://github.com/kwakseongjae/oh-my-design)이 그려요. `rules/30-design.md`의 원칙은 그 테마의 토큰을 기준으로 지켜요.

![bumpist-agents 0.2.0의 시안 고르기 페이지. Toss, Linear, Stripe를 참고한 검사 결과 화면 시안 3개가 있다. 어둡게를 누르자 세 시안이 어두운 화면으로 바뀌고, A 시안을 고른 뒤 메모를 써서 보내면 '보냈어요'가 나온다](https://raw.githubusercontent.com/parksubeom/bumpist-agents/v0.2.0/assets/process/choose-flow.png)

시안을 고르는 방식은 [ADR-015](./docs/suite/adr/015-visual-comps.md)에 정했어요. 실제 서비스를 만든 과정은 [bumpist-agents README](https://github.com/parksubeom/bumpist-agents#실제로-만든-과정)에 있어요.

## Bumpist 저장소

따로 써도 되고, 함께 쓰면 정해 둔 파일 형식으로 서로 이어져요. 저장소 여러 개에 걸친 결정 기록은 [docs/suite](./docs/suite/README.md)에 있어요.

| 저장소 | 들어 있는 것 |
| --- | --- |
| **bumpist-code** (여기) | Claude Code가 작업 전에 읽는 프론트엔드 규칙과 스킬 (Vue, React, Next.js) |
| [bumpist-design](https://github.com/parksubeom/bumpist-design) | 디자인 토큰과 React 부품 (`@bumpist/tokens`, `@bumpist/ui`) |
| [bumpist-agents](https://github.com/parksubeom/bumpist-agents) | 아이디어를 Next.js 서비스로 만드는 Claude Code 플러그인 |
| [bumpist-ship](https://github.com/parksubeom/bumpist-ship) | GitHub Actions 재사용 워크플로: 검사, Vercel 배포, npm 배포 |
| [claude-distill](https://github.com/parksubeom/claude-distill) | Claude Code 세션에서 알게 된 것과 함정을 기록하는 훅 |

## 기여

버그를 밟았거나 여러 프로젝트에 두루 쓸 규칙 아이디어가 있으면 [이슈](https://github.com/parksubeom/bumpist-code/issues)부터 열어 주세요. 한 프로젝트에서만 쓰는 규칙은 각 프로젝트의 `.claude/`에 두세요. 흐름과 커밋 규약은 [CONTRIBUTING.md](./CONTRIBUTING.md)에 있어요.

## 라이선스

MIT
