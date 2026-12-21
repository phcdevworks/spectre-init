# Changelog

All notable changes to this project will be documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the versioning reflects package releases.

## [Unreleased]

## [1.7.0] - 2026-12-22

**Release Title:** Repository Standard and Ecosystem Refresh

Contract change type: semantic change

### Added

- A manual `Publish to npm` GitHub Actions workflow publishes a tagged release
  through npm Trusted Publishing (OIDC), so no npm token is stored. It refuses
  to publish a version without a `v<version>` tag or one already on npm.
  Trusted Publishing must be configured for this package on npmjs.com before
  the first run.

### Changed

- Brought the repo to the companywide repo standard (`REPO_STANDARD.md` in both
  HQ roots, 2026-12-15): standard `.editorconfig`, `.gitattributes`, and
  `.claude/settings.json`, Dependabot config, and issue templates; every agent
  guide carries the required sections; guides name Claude Code without a model
  ID. Added `.codex/README.md` and a release-readiness playbook. Retired issue
  templates `docs_request.md`; their standard replacements cover them.
- Google Antigravity replaces Google Jules as the bounded automated-maintenance
  agent (Bradley Potts, 2026-12-15), with the same scope and commit authority:
  `JULES.md` is now `ANTIGRAVITY.md`, and every agent guide names Antigravity.
- CI uses `actions/checkout@v7`, matching the other npm packages.
- Claude Code now has read-only git access here, as companywide (Bradley
  Potts, 2026-12-12): it may read status, diffs, and history, and every
  mutating git command stays denied in the agent guides and
  `.claude/settings.json`. Codex still executes all commits and pushes.
- Refreshed generated templates to Astro 7.5.2 and Vite 8.4.5.
- Raised the `vanilla` and `shell-app` templates' `@phcdevworks/spectre-shell`
  pin to `^1.8.2`.
- Raised the generated templates' design-system pins to
  `@phcdevworks/spectre-tokens` `^4.20.0` and `@phcdevworks/spectre-ui`
  `^5.13.0` (all templates), `@phcdevworks/spectre-components` `^1.29.0`
  (`shell-app`), and `@phcdevworks/spectre-ui-astro` `^4.18.0` (`astro`),
  with regenerated template lockfiles.
- Updated the CLI runtime prompts dependency, development toolchain, manifest
  validation dependency, and npm package-manager declaration.
- Raised the supported Node.js range to `^22.22.2 || ^24.15.0 || >=26.0.0`
  to match the runtime `@inquirer/prompts` dependency tree and npm 12.
  Node 22.13–22.22.1 and 24.0–24.14 are no longer supported.

### Fixed

- CI now installs the npm version pinned in `packageManager` before
  `npm ci`, so Node 22 jobs no longer fail on the npm 12 lockfile. The
  matrix is now Node `22.x` and `24.x`.

## [1.6.0] - 2026-10-25

**Release Title:** Template Validation and Ecosystem Refresh

Contract change type: semantic change

### Changed

- Refreshed all generated templates to the current published Spectre ecosystem
  releases: shell 1.8.0, router 1.6.0, signals 1.6.1, tokens 4.15.0, UI 5.8.0,
  components 1.25.0, and the Astro adapter 4.14.0.
- Updated Astro to 7.4.2, Vite to 8.3.5, and the CLI development toolchain.

### Fixed

- `shell-app` and `vanilla` starters now type-check out of the box:
  `tsconfig.json` adds `vite/client` types, DOM libs, `noEmit`, and an
  `include` of `src` and `vite.config.ts`, and `package.json` adds a
  `typecheck` script. Previously `tsc --noEmit` failed with TS2882 on the
  shell CSS side-effect import.
- All three starters declare `@phcdevworks/spectre-manifest ^2.0.0` as a
  devDependency with a `check:ecosystem` script, so the manifest `$schema`
  path resolves and the manifest validates in a fresh scaffold.
- Renamed scaffolds no longer keep the literal `spectre-app` in the manifest's
  `ai.safeDefaults`; `check:manifest-names` now asserts no `spectre-app`
  string survives a rename.

Reported by a downstream integration using the `shell-app` starter.

## [1.5.0] - 2026-10-12

**Release Title:** Ecosystem and Tooling Refresh

Contract change type: semantic change

### Changed

- Standardized the package summary against the approved PHCDevworks product
  description.
- Refreshed the CLI development toolchain and generated template dependencies,
  including the current Spectre ecosystem, Astro, and Vite releases.
- Raised the minimum supported Node 22 release from 22.12 to 22.13 to match
  the current runtime and validation-tool engine requirements.

### Fixed

- Excluded generated template dependency, build, and framework cache
  directories from the published package.

## [1.4.0] - 2026-09-06

**Release Title:** Template Modernization and CLI Automation

Contract change type: additive

### Added

- Added `USAGE.md`, a standalone usage guide covering install, scaffold, and
  update flows for the `vanilla` and `shell-app` templates, linked from the
  README's documentation map.
- Template modernization (Phase 6): `beforeMount`/`afterMount` callbacks in
  both templates; `bootReady` observed via `effect()` and a `ShellPlugin`
  boot-logger demo in shell-app; route `meta: { title }` combined with
  `afterNavigate` for document-title management; and a `navigating` signal,
  driven by `routerOptions.onNavigationStart`/`onNavigationEnd`, reflecting
  loading state in the shell-app DOM via `effect()`. Requires
  `@phcdevworks/spectre-shell` `^1.5.0` for the new `routerOptions`
  passthrough on `BootstrapOptions`.
- Added `--template vanilla|shell-app|astro` for template selection in scripted
  scaffolding and as a preset for interactive setup.
- Added `--skip-install` to generate project files without installing
  dependencies. Local template dependency and build directories are excluded
  from scaffolded output.
- Added `update [path] --dry-run` to preview configuration overwrites and
  dependency version changes without writing files.
- Added CLI regression checks covering all templates, option validation,
  dry-run file preservation, repeated updates, and manifest naming.

### Changed

- Refreshed all generated templates to the current published Spectre ecosystem
  releases: shell 1.6.0, router 1.5.0, signals 1.4.0, tokens 4.8.0, UI 5.0.1,
  components 1.19.0, and the Astro adapter 4.8.0.
- Updated ESLint to 10.10.0, GitHub checkout and Node setup actions to v6, and
  CI coverage to test the minimum supported Node 22.12 release, current Node
  22, and Node 24.
- Ignored generated dependency and build directories at every repository depth
  so locally building a template does not cause the root lint gate to inspect
  compiled bundles.

### Fixed

- Shipped template ignore rules under a package-safe filename and restored
  `.gitignore` during scaffolding and updates, so installed CLI copies include
  the same ignore rules as the repository templates.
- Preserved the application package entry in generated and refreshed manifests
  when the project name matches the template default (`spectre-app`).

## [1.3.0] - 2026-08-10

Release Title: Template Expansion and Project Maintenance

Contract change type: additive

### Added

- Added `astro` template — an Astro starter wiring `@phcdevworks/spectre-ui-astro`
  components (`SpButton`, `SpCard`) with a shared `BaseLayout.astro`. New `astro`
  entry in the `PROJECT_TYPES` registry.
- Added a starter `spectre.manifest.json` to all three templates, declaring the
  scaffolded app as a single package that depends on the Spectre packages the
  template wires up. `spectre-init` renames the manifest's package entry,
  `system.name`, and `$id` to the scaffolded project name, the same way it
  patches `package.json`. README documents the manifest registration flow
  (`spectre-manifest-validate` / `spectre-manifest-check`).
- Added `spectre-init update [path]` command. Detects the project's template
  from its `@phcdevworks/*` dependencies, overwrites boilerplate config files
  (`.gitignore`, `AGENTS.md`, `tsconfig.json`, `vite.config.ts`/`astro.config.ts`,
  `spectre.manifest.json`), and bumps version pins for dependencies the
  project already declares to match the current template. Never touches
  `src/`, `package.json` scripts/name, or adds dependencies the project
  doesn't already have.

### Changed

- `PROJECT_TYPES` entries now declare their own `requiredFiles` list;
  `validateScaffold()` checks per-type required files instead of one shared
  Vite-shaped list, since the `astro` template has no `index.html`,
  `src/main.ts`, or `vite.config.ts`. `spectre.manifest.json` is now a required
  file for all three templates.
- Added or synchronized the published template lockfiles with their current
  dependency pins so generated projects support reproducible `npm ci` installs.
- Declared the generated Vite projects as ESM packages so their TypeScript Vite
  configs remain compatible with Vite's native configuration loader.

## [1.2.0] - 2026-07-23

Release Title: TypeScript 7 Toolchain Support

Contract change type: additive

### Changed

- Added TypeScript 7 support alongside TypeScript 6: internal tooling
  (ESLint/typescript-eslint) runs against TypeScript 6 via an
  `npm:@typescript/typescript6` alias since `typescript-eslint` does not yet
  support TypeScript 7's programmatic API; TypeScript 7's native compiler is
  available via the `@typescript/native` devDependency alias. Bumped
  `typescript-eslint` to `^8.65.0`.

## [1.1.0] - 2026-07-08

Release Title: Ecosystem Alignment and Release Tooling

Contract change type: additive

### Added

- Added `@phcdevworks/spectre-manifest` as a devDependency. `spectre.manifest.json`
  at the repo root declares this package's ecosystem role, layer, exports, and
  allowed dependency targets. `check:ecosystem` validates it in the check pipeline.
- Added `shell-app` template — a full shell starter wiring `bootstrapApp`, the
  router, reactive signals/effects, and `@phcdevworks/spectre-components`
  (`sp-button`).
- Added `check:version-sync` script (`scripts/check-readme-version.ts`) that
  verifies README version references stay in sync with `package.json`; wired
  into `npm run check`.
- Added `release:propose` script (`scripts/propose-version.ts`) that suggests
  the next semantic version bump based on `[Unreleased]` change classification.

### Changed

- Bumped `@phcdevworks/spectre-manifest` devDependency range to `^1.1.0`.
- Bumped `typescript-eslint` devDependency to `^8.63.0`.
- Bumped template dependency pins: `@phcdevworks/spectre-tokens` to `3.3.1`,
  `@phcdevworks/spectre-ui` to `2.7.1`, `@phcdevworks/spectre-ui-astro`
  reference to `3.4.1`.

## [1.0.0] - 2026-06-04

Release Title: First Public Release

### Added

- Initial Spectre scaffolding CLI with `spectre-init <project-name>`.
- TypeScript/Vite starter templates for `vanilla` and `shell-app` projects.
- Template project-name patching, scaffolded output validation, and automatic `npm install`.
- Interactive prompts when `spectre-init` is run with no arguments: project name (with validation), project type selection (with descriptions), output directory (defaults to `./`), and a confirmation summary before any files are written.
- `PROJECT_TYPES` registry in `src/index.ts` — extensible map used by both the interactive type selector and the template copy path. Adding a new template only requires a new entry here.
- `@inquirer/prompts` dependency for interactive CLI prompts.
- Help text updated to document the no-argument interactive mode.
- GitHub Actions CI workflow running `npm run check` against Node 22 and 24 matrix.
- ESLint flat config (`eslint.config.ts`) with `typescript-eslint`; `jiti` added as devDependency so TypeScript config loads correctly.
- `npm run lint`, `npm run format`, and `npm run check` scripts wired in `package.json`.
- Standardized documentation structure: `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`, `ROADMAP.md`, `TODO.md`, and `AGENTS.md`.
- `CLAUDE.md` — primary development guide for Claude Code as main developer.
- `CODEX.md` documenting OpenAI Codex's secondary release-agent role, startup checklist, guardrails, and handoff format.
- README link to the repository AI development guidance files.
- `.github/copilot-instructions.md` defining GitHub Copilot as a support assistant with repository-specific coding constraints.
- AI-agent coordination guidance in `AGENTS.md` covering companion files, precedence, and handoff rules.
- `.gitattributes` with comprehensive LF normalization and binary safety rules.
- `.editorconfig` for consistent editor behavior.
- `.vscode/` settings and extension recommendations.
- Dependabot weekly npm update schedule.

### Changed

- Package version prepared as `1.0.0` for the first release.
- `src/index.ts` refactored: all arg-dispatch logic moved inside `main()`, module top-level is now declarations only.
- Non-interactive path (name passed as positional arg) is preserved for scripting and CI compatibility.
- `AGENTS.md` now serves as the canonical cross-agent coordination document for Claude Code, Codex, Copilot, and Jules.
- `CLAUDE.md`, `CODEX.md`, Copilot instructions, Claude permissions, CodeRabbit review config, and the pull request template now align on AI-agent roles and release handoffs.
- README AI guidance reference now points to `AGENTS.md` first.
- Bumped `fs-extra` to `^11.3.5`, `@types/node` to `^25.7.0`, `typescript-eslint` to `^8.59.3`.

[unreleased]: https://github.com/phcdevworks/spectre-init/compare/v1.6.0...HEAD
[1.6.0]: https://github.com/phcdevworks/spectre-init/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/phcdevworks/spectre-init/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/phcdevworks/spectre-init/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/phcdevworks/spectre-init/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/phcdevworks/spectre-init/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/phcdevworks/spectre-init/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/phcdevworks/spectre-init/tree/v1.0.0
