> This English README may lag behind the Korean [README.md](./README.md), which is the source of truth.

<h1 align="center"><img src="./assets/banner.svg" alt="bumpist-code" width="100%"></h1>

<p align="center">
  <a href="https://github.com/parksubeom/bumpist-code/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/parksubeom/bumpist-code/ci.yml?branch=main&style=flat-square&label=CI"></a>
  <a href="https://www.npmjs.com/package/bumpist-code"><img alt="npm" src="https://img.shields.io/npm/v/bumpist-code?style=flat-square&color=4F46E5&label=npm"></a>
</p>

Frontend rules and skills that Claude Code reads before it works. `npx bumpist-code init` copies rule documents and skills into the `.claude/` folder of a Vue, React or Next.js project, and Claude Code then follows those rules for folder layout, components and tests.

The latest npm version is 0.6.0. It contains 13 shared rule files, rules per framework, and 14 skills, and every rule has an [ID](#rule-ids).

## Why it exists

Given the same task, Claude Code laid out folders, state and tests differently in every project, and sometimes installed packages or changed settings nobody asked for. So the standards are written down as rule documents that Claude Code reads before it starts. You describe what you want instead of memorising the rules.

## Try it

You need Node 18 or later and [Claude Code](https://claude.com/claude-code). No account or server.

```sh
cd my-project
npx bumpist-code@latest init vue     # vue | react | next (detected from package.json if omitted)
git add .claude docs/ai CLAUDE.md && git commit -m "chore: adopt bumpist-code guide"
```

- `.claude/skills`, `.claude/rules` and `docs/ai` are copied, and the version is written to `.claude/.guide-version`.
- If there is no `CLAUDE.md`, one is created. If there is, the CLI prints the lines to add.
- Then open Claude Code and say "plan this feature".

The rules are **copied** into your project. Nothing links back to this repository, so you keep the version you installed until you run `init` again. Pin a version with `npx bumpist-code@0.6.0 init vue`.

To start a new project in an empty folder, use the `setup-fe-project` skill. Running `init` in a folder without `package.json` copies this skill too. In an empty folder, name the framework:

```sh
npx bumpist-code@latest init next
```

Then ask Claude Code to "set up a new project". It creates a pnpm and Turborepo monorepo with linting and test tooling. Versions 0.5.1 and earlier do not copy this skill, so use 0.6.0 or later.

## Skills

Say what you want to do and the matching skill is used.

| When you say | Skill |
| --- | --- |
| "Where do I start?" | `dev-workflow` |
| "Plan this feature first" | `plan-feature` |
| "Set up a new project" | `setup-fe-project` |
| "Make a button component" | `create-component` |
| "Build this Figma screen" | `implement-from-figma` |
| "Add a member list screen" | `create-slice` |
| "Regenerate the API types" | `gen-api-types` |
| "Update the design tokens" | `gen-tokens` |
| "Add tests" | `write-test` |
| "This doesn't work" | `debug-issue` |
| "Record this decision" | `create-adr` |
| "Review my changes" | `review-changes` |
| "Tidy up the commits" | `prepare-commit` |
| "Open a PR" | `prepare-pr` |

## When it does not fit

It is for TypeScript frontends built with Vue, React or Next.js (App Router) and Claude Code. In an existing project it only adds documents, so you can remove it by deleting the files in `.claude/`.

- You don't use Claude Code.
- You use Angular, Svelte or Solid.
- Your team already has its own standard.
- If you don't want pnpm, Turborepo and Feature-Sliced Design for a new project, skip `setup-fe-project`. The other rules and skills still apply.

## Rule IDs

Each rule has an ID that never changes, such as `CORE-001`. The wording of a rule can change while its ID stays the same, so other tools can point at rules by ID. For example, bumpist-agents records broken rules by ID in its quality report (C5), which lets you count which rules break most often.

The ID sits in an HTML comment above the rule, so readers don't see it:

```md
<!-- rule: CORE-001 | severity: error | enforce: review -->
- 명시되지 않은 패키지, 설정을 임의로 추가하지 않는다.
```

`node scripts/build-rules-index.mjs` collects them into [`rules.json`](https://parksubeom.github.io/bumpist-code/rules.json). CI (`rules-index`) fails if the IDs change and `rules.json` is not rebuilt. All 248 rules have IDs. How to add one is in [docs/rule-ids.md](./docs/rule-ids.md) (Korean).

## Stack

- **Shared:** TypeScript strict, TanStack Query, openapi-typescript, Tailwind v4 with cva/cn and design tokens, Feature-Sliced Design, pnpm and Turborepo, Vitest, Playwright and Storybook, oxlint, ESLint, Prettier, commitlint and husky
- **Vue:** Vite, Vue Router, Pinia, Vue Query, vue-i18n, @vue/test-utils
- **React:** Vite, React Router, Zustand, React Query, react-i18next, React Testing Library
- **Next.js:** App Router, RSC fetch and Server Actions, Zustand, React Query, next-intl, React Testing Library

The design baseline is the [bumpist-design](https://github.com/parksubeom/bumpist-design) principles UI-003 to UI-011, applied to screen code in [`rules/30-design.md`](./rules/30-design.md). Corners come in two kinds, controls and containers. Their values come from the tokens: 12 and 16px by default, or the values of a real design system when the theme was taken from one.

## In the Bumpist pipeline

[bumpist-agents](https://github.com/parksubeom/bumpist-agents) is a Claude Code plugin that turns a one-line idea into a Next.js service. It uses this repository like this:

- The scaffold stage installs this repository's Next.js rules and skills into the service's `.claude/` folder, and the code after that follows them.
- The verify stage records broken rules by [rule ID](#rule-ids).
- In the design stage, the person compares three comps of the core screen in the browser and picks one. Each comp is generated from a real service's design system (DESIGN.md). The chosen comp's colors and corners become a [bumpist-design](https://github.com/parksubeom/bumpist-design) theme, and [oh-my-design](https://github.com/kwakseongjae/oh-my-design) draws the core screen. `rules/30-design.md` then applies to that theme's tokens.

![The comp-picking page of bumpist-agents 0.2.0, with three comps of a results screen based on Toss, Linear and Stripe. Switching to dark turns all three dark; picking comp A and sending a note shows a confirmation](https://raw.githubusercontent.com/parksubeom/bumpist-agents/v0.2.0/assets/process/choose-flow.png)

How comps are picked is decided in [ADR-015](./docs/suite/adr/015-visual-comps.md) (Korean). The [bumpist-agents README](https://github.com/parksubeom/bumpist-agents) shows how a real service was built with it (Korean).

## Bumpist repositories

| Repository | What it contains |
| --- | --- |
| **bumpist-code** (here) | Frontend rules and skills that Claude Code reads before it works (Vue, React, Next.js) |
| [bumpist-design](https://github.com/parksubeom/bumpist-design) | Design tokens and React components (`@bumpist/tokens`, `@bumpist/ui`) |
| [bumpist-agents](https://github.com/parksubeom/bumpist-agents) | A Claude Code plugin that turns an idea into a Next.js service |
| [bumpist-ship](https://github.com/parksubeom/bumpist-ship) | Reusable GitHub Actions workflows: checks, Vercel deploys, npm publishing |
| [claude-distill](https://github.com/parksubeom/claude-distill) | Hooks that record what Claude Code learned and the gotchas it hit in each session |

## License

MIT
