# Contributing to open.football.championship

Thanks for your interest! This is a deterministic football championship
monorepo — keep changes focused and keep the simulation reproducible.

## Development setup

```bash
git clone https://github.com/hieudoanm/open.football.championship
cd open.football.championship

# Rust engine
cargo build --workspace
cargo test --workspace

# WASM package + landing site
pnpm install
pnpm --filter @open.football.championship/landing dev

# Python data pipeline
pnpm data:build    # if data shapes change
```

## Ground rules

- **Determinism**: the Rust engine must stay pure and seeded — the same
  inputs produce byte-identical fixtures, tables, and Monte Carlo
  distributions on every platform. No clocks, randomness, or I/O in the
  engine.
- **Rust**: `cargo fmt --all -- --check`,
  `cargo clippy --workspace --all-targets -- -D warnings`, and
  `cargo test --workspace` must stay green. Run the WASM build script and
  smoke test after touching engine or binding code.
- **Landing**: `output: "export"` stays; `pnpm typecheck`, `pnpm lint`,
  `pnpm test`, `pnpm build` must pass — preferably also
  `pnpm --filter @open.football.championship/landing test:e2e` after engine
  or UI changes.
- **Coverage**: `pnpm test:coverage:all` — Rust, landing, and Python coverage
  each stay at or above 80%.
- **Data**: canonical data lives in the Python pipeline; never edit generated
  artifacts by hand. Tournament formats must follow the documented real-world
  regulations in `AGENTS.md` (or be clearly marked as estimates).
- **Commits**: Conventional Commits (`feat:`, `fix:`, `docs:`, …) — enforced
  by commitlint via Husky.

## Pull requests

1. Fork and branch from `master`.
2. Run the validation commands above.
3. Open a PR with a clear Conventional Commit-style title and a short
   explanation of the _why_.

## Reporting issues

Use the [issue tracker](https://github.com/hieudoanm/open.football.championship/issues).
For simulation bugs, include the seed, format, and inputs — determinism makes
every report exactly reproducible.
