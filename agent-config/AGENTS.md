# Stellar Workshop Agent Rules

Use these rules when generating workshop apps. The goal is to create a small, working Stellar testnet app from a single prompt.

## Project Structure

Always create the generated app as a monorepo:

```txt
<app-name>/
  packages/
    contract/
    app/
```

- Smart contracts live in `packages/contract/contracts/<contract-name>`.
- Frontend code lives in `packages/app`.
- Do not create sibling folders like `<app-name>-web` or `<app-name>-contract`.
- Keep deployment data in `packages/contract/deployments.json`.
- Generate frontend contract bindings into `packages/app/lib/contracts/` when bindings are used.

## Default Stack

- Network: Stellar testnet
- Contract: Soroban Rust with `soroban-sdk`
- Contract build: `stellar contract build`
- Contract deploy: `stellar contract deploy`
- Frontend: Next.js App Router, TypeScript, Tailwind CSS, shadcn/ui
- Wallet: Freighter first
- SDK: `@stellar/stellar-sdk`
- Asset: native XLM through the Stellar Asset Contract unless otherwise requested

## Implementation Rules

- Start with the contract, then tests, then frontend.
- Add tests for each state-changing contract function.
- Require auth for user-owned actions.
- Use stroops for XLM amounts in contract and SDK code.
- Prefer persistent storage for app state and instance storage for config.
- Keep apps minimal: one contract, one frontend, no backend, no database, no auth server unless explicitly requested.
- Add clear loading, error, success, and empty states in the frontend.
- Keep all generated instructions reproducible from a fresh clone.

## Deliverables

Every generated app must include:

- Contract source code
- Contract tests
- Frontend page
- Wallet connection helper
- Contract interaction helper
- Deployment script
- `deployments.json`
- README with setup, test, build, deploy, and run commands

## Verification

Before completion, run the feasible checks for the generated app:

```bash
cargo test
stellar contract build
pnpm --filter app build
```

If a command cannot run because a local dependency is missing, document the blocker and the exact command the participant should run after installing it.
