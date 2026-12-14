# AI Assistant Instructions

This is a location-independent baseline. Its normalized text is intentionally
shared by Codex, Claude, Cursor, and GitHub Copilot entry points in the
superproject and its root-declared submodules. It contains shared safeguards
only; repository documentation and configuration remain authoritative for
repository-specific rules.

## Required Hexalith LLM Baseline

Before working in a Hexalith repository, locate, read, and follow
`hexalith-llm-instructions.md`.

- If the current repository contains that file at its root, read that copy.
- Otherwise, use `git rev-parse --show-superproject-working-tree` to locate an
  enclosing superproject. When it returns no path, use the current repository
  root as the workspace. Then read
  `<workspace>/references/Hexalith.AI.Tools/hexalith-llm-instructions.md`.
- Before using that workspace copy, confirm its root `.gitmodules` declares
  `references/Hexalith.AI.Tools` as a root submodule.
- Do not initialize or update a nested submodule to locate this file. If no
  permitted location exists, stop and report the missing baseline as a blocker.

## Working in a Repository

- Work from the repository that owns the change.
- Before changing code, configuration, data, or documentation, inspect the
  relevant tracked repository guidance and configuration, including build files,
  `.editorconfig`, `.gitattributes`, tests, and architecture documentation.
- Preserve user changes. Do not revert, overwrite, clean, stage, commit, push,
  branch, or update dependencies unless the task explicitly requires it.
- Validate changes with the narrowest relevant checks and report any blocker
  with the exact command and result.

## Agent Skills

- A repository-local agent skill is a `SKILL.md` manifest and its supporting
  files.
- Never discover, load, or execute an agent skill located in a repository's
  `references/` directory. This restriction does not prevent reading ordinary
  source files or documentation in that directory when the task requires it.
- If a requested skill is available only from `references/`, explain that it is
  unavailable and use an allowed alternative.

## Git and Submodules

- Before Git work, inspect the current repository's branch, working tree,
  remotes, and recent history.
- Any assistant that proposes or generates a commit message—including Claude,
  Codex, Cursor, GitHub Copilot, and Visual Studio's Copilot commit-message
  generator—must follow the Conventional Commits policy enforced by
  `references/Hexalith.Builds/Github/guard/commitlint_bridge.mjs`.
- Generate a Conventional Commit header in the form
  `<type>[optional scope][!]: <description>`. Allowed types are `build`, `ci`,
  `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, and `test`
  (`chore` is disallowed). Use a concise lowercase imperative description, a
  space after the colon, and no trailing period. Put supporting detail in a
  body after a blank line instead of lengthening the header.
- Never exceed the configured `header-max-length` for the commit title/header
  or `body-max-line-length` for any body line. This repository sets both limits
  to 200 characters.
- Validate committed history against `origin/main` with
  `python3 references/Hexalith.Builds/check.py` before pushing. Never bypass
  commit validation.
- Before integrating a dependency or bot branch, verify every incoming commit
  against the same Conventional Commit rules. Integrate branches with invalid
  messages using a squash merge and one validated Conventional Commit. Keep
  published history and commitlint rules intact.
- In an umbrella workspace, initialize or update only dependencies declared by
  the top-level workspace `.gitmodules` file.
- Never initialize or update a submodule's nested submodules unless the user
  explicitly requests that nested work. Never use recursive or remote submodule
  updates by default.
- If nested submodules were initialized accidentally, deinitialize them before
  continuing.

## Shared Entry Points

- Keep `AGENTS.md`, `CLAUDE.md`, and `.github/copilot-instructions.md`
  synchronized as normalized text when intentionally updating this shared
  baseline.
- Keep repository-specific instructions in repository documentation or
  configuration, not in these universal entry points.
<!-- hexalith-cicd:begin -->
CI/CD is owned by Hexalith.CiCd.

Hexalith.CiCd owns `.github/workflows/**`, `.github/hexalith-ci.json`,
`.github/dependabot.yml`, the `references/Hexalith.Builds` gitlink and its
`.gitmodules` section, the delivered CI/CD instruction blocks in `AGENTS.md`,
`CLAUDE.md` and `.github/copilot-instructions.md`, and the required
`permissions.deny` entries in `.claude/settings.json`. Do not edit those owned
files or portions from a module. Propose policy changes in Hexalith.CiCd.
Preserve instructions, settings and submodule sections outside those portions.

At the repository root, the guard forbids release configuration
(`.releaserc*`, `release.config.*`) and commitlint configuration
(`commitlint.config.*`, `.commitlintrc*`). In the root `package.json` it forbids the
top-level `release` and `commitlint` keys and dependency entries for
`semantic-release`, `@semantic-release/*` and `@commitlint/*` under
`dependencies`, `devDependencies`, `optionalDependencies` and
`peerDependencies`. It also forbids commitlint lines in `.husky/commit-msg`
and files matching `**/Directory.Build.rsp` or `**/bmad-testarch-ci/**`
throughout the repository.

When CI fails, fix the product code, tests or dependencies. If the pipeline is
defective, report the failure and run link to Hexalith.CiCd without working
around it. Before every push, run `python3 references/Hexalith.Builds/check.py`
from the module root and require success. Do not disable or suppress dependency
audits, skip or filter out test projects, weaken checks, or add CI skip markers
(including `[skip ci]` variants) or `skip-checks` commit trailers. Do not write
tests that assert workflow YAML text.

Keep product gates: compilation, tests, security and dependency scans, commit
format and package publishing. Module-specific product checks belong in custom
actions enabled through Hexalith.CiCd. Checks of CI itself, agent tooling, story
evidence or workflow YAML do not belong in module CI. Releases follow the
centrally scheduled nightly process.

Start each product branch from current `main`: fetch `origin main` immediately
before creating the branch from `origin/main`. Do not reuse an older base that
predates delivered CI/CD changes. Use the restricted module credential. Report
permission refusals without switching credentials or broadening access.
GitHub permits PR Update branch with the restricted module credential even
when it imports changed workflows. Do not use it to import owned CI/CD changes.
Fetch current `main`, create a new product branch, and reapply only product
changes instead.

Launch Claude Code from the module root. The project-local `Edit` deny rules
protect the whole-owned workflow/config files and Builds subtree while keeping
reads available. File rules cannot target JSON keys or instruction marker
ranges: these instructions and the shared guard protect the owned portions of
settings, instruction files and `.gitmodules`. Never install these denies in
machine-wide settings or work around them through another tool.
<!-- hexalith-cicd:end -->

<!-- bmad:context -->
<!-- Verified 2026-12-04 against 10de2c1. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## Hexalith.PolymorphicSerializations

Polymorphic `System.Text.Json` serialization library (`net11.0`) and Roslyn incremental source generator (`netstandard2.0`) for C#/.NET. Built on .NET SDK `11.0.100` (`global.json`) with xUnit v3, Shouldly, and Central Package Management. Usage docs live in `README.md`, runnable sample in `examples/DeserializeFileMessages/`, and platform baseline rules in `references/Hexalith.AI.Tools/hexalith-llm-instructions.md`.

## Policy

- Keep implementation simple and pragmatic; keep `Hexalith.PolymorphicSerializations` free of external runtime dependencies (use .NET BCL / `System.Text.Json` only).
- Do not implement capabilities owned by other Hexalith modules (`EventStore`, `Memories`, `FrontComposer`, etc.); keep this repository strictly scoped to polymorphic JSON serialization and its source generator.
- Never bump or edit `references/Hexalith.Builds` from this repository — `Hexalith.CiCd` owns it and reverts local bumps automatically; propose build or CI changes in `Hexalith.CiCd`.
- Use Microsoft Learn (`https://learn.microsoft.com/`) as the authoritative reference for .NET, `System.Text.Json`, and Roslyn APIs.

## Where things are

- Runtime library: `src/libraries/Hexalith.PolymorphicSerializations/` (`PolymorphicSerializationAttribute.cs`, `PolymorphicSerializationResolver.cs`, `PolymorphicHelper.cs`)
- Roslyn source generator: `src/libraries/Hexalith.PolymorphicSerializations.CodeGenerators/SerializationMapperSourceGenerator.cs`
- Unit tests: `test/Hexalith.PolymorphicSerializations.Tests/`
- End-to-end sample: `examples/DeserializeFileMessages/`
- CI README/package verification: `scripts/validate-readme-sample.py` (invoked by `.github/actions/after-unit-tests/action.yml`)

## Running and verifying

- Target .NET SDK `11.0.100` (`rollForward: latestPatch` in `global.json`): runtime, tests, and sample target `net11.0`; `CodeGenerators` must remain `netstandard2.0`.
- Run tests against the test project, not the solution: `dotnet test --project test/Hexalith.PolymorphicSerializations.Tests/Hexalith.PolymorphicSerializations.Tests.csproj` (`global.json` uses Microsoft.Testing.Platform). For single-test filtering, invoke the built test executable with `-class` or `-method` instead of `dotnet test --filter`.
- After a Release build, run `python3 scripts/validate-readme-sample.py` to verify NuGet packing and the `README.md` Quick Start sample — `references/Hexalith.Builds/check.py` skips CI's `after-unit-tests` hook locally.
- Run `python3 references/Hexalith.Builds/check.py` only on a clean git working tree and index (after committing, before pushing); its commitlint rejects `chore:` commits (use `build`, `ci`, `docs`, `feat`, `fix`, `perf`, `refactor`, `revert`, `style`, or `test`).

## Conventions that differ from defaults

- Keep `PolymorphicSerializationAttribute` and `SerializationMapperSourceGenerator` in lockstep: the generator matches the attribute's metadata name, reads positional constructor arguments by index (`[0]` name, `[1]` version), and duplicates the `{Name}V{Version}` discriminator rule.
- In `src/libraries/Hexalith.PolymorphicSerializations.CodeGenerators/`: keep `netstandard2.0`, `<SuppressDependenciesWhenPacking>true</SuppressDependenciesWhenPacking>` (avoids `NU5128`), no `<GeneratePackageOnBuild>`, and emit `<content>` rather than `<summary>` XML doc tags on generated `partial record` types so user doc comments do not collide.
- Keep `<ProjectRoot>` overridden after importing `Hexalith.Build.props` in root `Directory.Build.props`; removing or moving it breaks `dotnet pack` with `NU5019` (`references/README.md` not found).
- Do not re-enable `new()`, apparent `var`, or `[]` collection expressions in `.editorconfig`; they are disabled intentionally for StyleCop compatibility, so use explicit types and `new T(...)`.

## Known pitfalls

- Do not change the fenced-block count or order under `README.md` `## Quick Start` without updating `scripts/validate-readme-sample.py` — CI parses exactly two `csharp` blocks (`Models.cs`, `Program.cs`) and one `text` expected-output block and asserts exact stdout against freshly packed `.nupkg`s.

<!-- /bmad:context -->
