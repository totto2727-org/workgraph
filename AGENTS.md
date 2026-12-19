# Workgraph

Standalone MoonBit workspace for typed sequential graphs (`workgraph-core`), provider-neutral LLM and coding-agent nodes (`workgraph-llm`, `workgraph-agent-cli`), Codex/OpenCode CLI adapters (`workgraph-codex-cli`, `workgraph-opencode-cli`), and Mermaid visualization (`workgraph-visualization`).

## Scope and rules

- **Module boundaries**: Keep provider-neutral contracts in `workgraph-agent-cli`; provider-specific options belong only in `workgraph-codex-cli` and `workgraph-opencode-cli`. Keep `workgraph-llm` provider-neutral.
- **Runtime model**: Execution is sequential with invocation-local state updated only through reducers, declared-route compilation checks, cancellation-aware cleanup, and scoped `ResourceStore` lifetimes. The formal core runtime contract lives in `specs/workgraph-runtime.fsl`.
- **Targets**: `workgraph-core` and `workgraph-visualization` prefer `wasm` (`js`, `native`, `wasm`); `workgraph-llm` prefers `js` (`js`, `native`, `wasm1`); `workgraph-agent-cli`, `workgraph-codex-cli`, and `workgraph-opencode-cli` prefer `wasm` (`wasm`, `native`). Keep production sources target-neutral per module; fake CLI process tests are native-only.
- **Dependencies & publishing**: Keep dependencies registry-resolved in CI (do not point `moon.work` at local SDK checkouts) and preserve each module's `moon.mod` target declarations. Publishing is driven solely by `.github/workflows/publish.yml` on `main`; never publish locally.
- **Documentation**: Keep root and per-module `README.mbt.md` physical with `README.md -> README.mbt.md`. Keep detailed API/runtime docs in `package/workgraph-core/docs/` (`interfaces.md`, `core-guide.md`, `architecture.md`, `testing.md`) in English and synchronized with public API changes.

## Commands

Run from the repository root inside `nix develop` (use `nix develop .#ci` when validating Codex or OpenCode CLI process tests):

- `moon update` — Resolve published module dependencies.
- `moon fmt --check` — Verify formatting across modules and literate READMEs.
- `moon info` — Regenerate package interface metadata after public API changes.
- `moon check` / `moon test` / `moon build` — Check, test, and build all workspace modules for their preferred targets.
- `moon package --list` — Verify files included in each published module.
- `moon run package/workgraph-core/src/examples/basic` — Run the basic typed graph example (also `workgraph-llm` and `workgraph-visualization`; CLI adapter examples require `--target native` and local credentials).
