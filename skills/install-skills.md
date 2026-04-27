# Recommended Agent Skills

Install these before the workshop when your agent supports the open Agent Skills format.

## Primary Stellar Skill

```bash
npx skills add https://github.com/stellar/stellar-dev-skill
```

Use this as the main Stellar/Soroban development skill. It covers contracts, frontend SDK usage, wallets, RPC, assets, testing, and security.

## OpenZeppelin Skills

```bash
npx skills add OpenZeppelin/openzeppelin-skills
```

Use this when the app needs secure contract patterns, tokens, access control, pausable contracts, or upgradeability. Do not force OpenZeppelin dependencies into simple apps unless they are useful.

## Cuyo Connect Stellar Skill

```bash
npx skills add cuyoconnect/stellar@stellar-skills
```

Use this as a compact ecosystem reference for wallets, protocols, tools, RPC endpoints, and Spanish/LatAm-friendly Stellar workshop context.

## Recommended Priority

1. Use the local workshop rules first: `AGENTS.md`.
2. Use `stellar-dev-skill` for Stellar implementation details.
3. Use OpenZeppelin skills only for contract security/library patterns.
4. Use Cuyo Connect skills as a quick ecosystem reference.
