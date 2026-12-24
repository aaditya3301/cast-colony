# Cast Colony

A Farcaster Mini App strategy-game prototype built with Next.js and Web3 libraries. The interface includes a game map, territory and resource management, and wallet integration. The project includes an experimental Tomo-Labs integration.

## Stack

Next.js, TypeScript, React, Tailwind CSS, Farcaster Mini App SDK, Wagmi, Viem, ethers, Neon and Solidity/Hardhat.

## Local development

```sh
npm ci
npm run dev
```

The client lives under `src/app` and `src/components`, with database-backed API routes for players and tiles. See `hardhat.config.js` and the contract source for development configuration. Keep RPC credentials and database credentials outside source control.

This is a prototype: the database routes are not a verified onchain source of truth. A production release would require transaction verification, ownership checks, and a review of contract and database consistency. No yield, prize, or investment returns are guaranteed.

The original README identifies an MIT license; confirm the license before redistribution.
