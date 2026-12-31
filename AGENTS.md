# Repository instructions

## Scope

- Use Blood for all executable project code, including website logic, automation, and runnable examples. Use Markdown for content and native configuration files for infrastructure and tools.
- Read the nearest `AGENTS.md` and `README.md` before editing an area. Keep a `README.md` in each project-owned folder that explains its purpose and any commands needed to use it.
- Use [`website/`](website/AGENTS.md) for blood-lang.ir, [`social-media/`](social-media/AGENTS.md) for social content, and [`courses/`](courses/AGENTS.md) for curriculum and teaching material.
- Keep course objectives, prerequisites, and lesson order in `courses/`. Link to that source when writing related website or social content.

## Blood skill and code

- Read and use the [repository copy of the Blood skill](.agents/skills/blood/SKILL.md) for Blood code, manifests, tooling, and technical teaching content. If another `blood` skill is installed, explicitly select this path for work in this repository.
- Follow the compiler version in [`workspace.blood`](workspace.blood). Update the [local skill snapshot](.agents/skills/blood/README.md) when updating the compiler pin.
- Prefer the standard library and established Blood packages. Consult the pinned toolchain with `blood guide`, `blood map --sig`, and `blood pkg search`. Grant dependencies the capabilities they need and commit `package.lock` when Blood generates it.
- Use explicit visibility and clear names. Add `///` documentation to explain the purpose or contract of public APIs and `//` comments for non-obvious decisions, invariants, and teaching points.
- Run `blood check` and `blood lint` after Blood changes. Run `blood test` for affected packages that have tests, and build or run affected entry points. Execute teaching examples and verify their documented output.
- Put local build artifacts in the root `build/` directory.

## Git

- Keep commits logically scoped. Create one or more commits as the work warrants, using clear imperative subjects such as `docs(courses): outline the beginner curriculum`.
- Inspect the staged diff and run `git diff --cached --check` before committing. Keep credentials, machine-specific settings, and generated artifacts out of commits.
