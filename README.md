# Stellar Vibe Coding Skeleton

This folder is a docs-only skeleton for workshop repositories. It does not scaffold the monorepo directly. Instead, it defines the structure, defaults, prompts, and agent instructions that participants can use to generate a working Stellar app with an AI coding agent.

## Goal

Participants should be able to:

1. Clone a prepared workshop repo.
2. Install recommended agent skills.
3. Paste one app prompt.
4. Get a working Stellar testnet app with a Soroban contract and frontend.

## Generated App Structure

Agents should create apps using this structure:

```txt
<app-name>/
  AGENTS.md
  CLAUDE.md
  README.md
  package.json
  pnpm-workspace.yaml
  Cargo.toml

  packages/
    contract/
      Cargo.toml
      deployments.json
      scripts/
        deploy.sh
        generate-bindings.sh
      contracts/
        <contract-name>/
          Cargo.toml
          src/
            lib.rs
            test.rs

    app/
      package.json
      app/
        layout.tsx
        page.tsx
      components/
      lib/
        wallet.ts
        contract.ts
        deployments.ts
      .env.example
```

## Default Stack

- Stellar testnet
- Soroban smart contracts in Rust
- `soroban-sdk`
- Stellar CLI for build, deploy, invoke, and bindings
- Next.js App Router frontend
- TypeScript
- Tailwind CSS
- shadcn/ui
- Freighter wallet
- `@stellar/stellar-sdk`
- Native XLM through the Stellar Asset Contract unless the prompt asks for another asset

## Required Agent Behavior

- Create only one app folder for the generated project.
- Put all contract code under `packages/contract`.
- Put all frontend code under `packages/app`.
- Do not create sibling frontend or contract projects outside `packages/`.
- Add contract tests for every public state-changing function.
- Use stroops internally for XLM amounts.
- Store deployed contract IDs in `packages/contract/deployments.json`.
- Document install, test, build, deploy, and dev commands in the generated app `README.md`.

## Files In This Skeleton

- `agent-config/AGENTS.md`: Copy into the generated app root.
- `agent-config/CLAUDE.md`: Claude Code compatibility shim.
- `skills/install-skills.md`: Recommended skill installation commands.
- `MCP.md`: Optional Stellar XDR MCP setup.

## Recommended Workshop Flow

```bash
# Optional but recommended before the workshop
npx skills add https://github.com/stellar/stellar-dev-skill
npx skills add OpenZeppelin/openzeppelin-skills
npx skills add cuyoconnect/stellar@stellar-skills
```

Then tell your coding agent what kind of app you want to build. The agent will automatically read `AGENTS.md` and use the rules to structure your project correctly.
