> This English README may lag behind the Korean [README.md](./README.md), which is the source of truth.

<h1 align="center"><img src="./assets/banner.svg" alt="bumpist-code" width="100%"></h1>

<p align="center">
  <a href="https://github.com/parksubeom/bumpist-code/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/parksubeom/bumpist-code/ci.yml?branch=main&style=flat-square&label=CI"></a>
  <a href="https://www.npmjs.com/package/bumpist-code"><img alt="npm" src="https://img.shields.io/npm/v/bumpist-code?style=flat-square&color=4F46E5&label=npm"></a>
</p>

Frontend rules and skills that Claude Code reads before it works. Add them to a project once, and Claude Code lays out folders, components and tests the same way every time. Works with Vue, React and Next.js projects.

The latest npm version is 0.6.0. It contains 13 shared rule files, rules per framework, and 14 skills.

## Try it

Open [Claude Code](https://claude.com/claude-code) in your project folder and say:

```
Run npx bumpist-code@latest init to install the rules
```

You can also run it in a terminal yourself. You need Node 18 or later.

```sh
npx bumpist-code@latest init
```

The framework is detected from `package.json`. To start from an empty folder, name the framework (`init next`) and then ask Claude Code to "set up a new project".

## What to say

| When you say | Claude Code |
| --- | --- |
| "Plan this feature first" | asks what you want, writes a step-by-step plan and checks it with you |
| "Add a member list screen" | scaffolds the screen, data and API code in the agreed folder layout |
| "Build this Figma screen" | turns the Figma design into code that uses the design tokens and rules |
| "Add tests" | picks the right kind of test and writes it |
| "This doesn't work" | reproduces the problem, fixes the cause and adds a test so it stays fixed |
| "Tidy up the commits" | runs the checks and writes commit messages that follow the rules |

All 14 skills are listed in the [details](docs/reference.en.md#skills).

## Good to know

- The rules are copied into your project. Run `init` again to get newer rules.
- Commit the installed `.claude/` folder and `CLAUDE.md`, and your teammates get the same rules.
- If it doesn't fit, delete the files in `.claude/`.

## When it does not fit

- You don't use Claude Code.
- You use Angular, Svelte or Solid.
- Your team already has its own standard.

## Learn more

- [Details](docs/reference.en.md): what gets installed, the 14 skills, rule IDs, stack, design baseline
- To build a service from a one-line idea, use [bumpist-agents](https://github.com/parksubeom/bumpist-agents). It installs these rules and writes code that follows them. See [In the Bumpist pipeline](docs/reference.en.md#in-the-bumpist-pipeline).

| Other Bumpist repositories | What it contains |
| --- | --- |
| [bumpist-agents](https://github.com/parksubeom/bumpist-agents) | A Claude Code plugin that turns a one-line idea into a Next.js service |
| [bumpist-design](https://github.com/parksubeom/bumpist-design) | Design values such as colors and spacing, and components such as buttons |
| [bumpist-ship](https://github.com/parksubeom/bumpist-ship) | Settings that add automatic checks and deploys to a repository |
| [claude-distill](https://github.com/parksubeom/claude-distill) | Hooks that record what Claude Code learned and the gotchas it hit |

## License

MIT
