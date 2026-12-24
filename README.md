# Blockchain Lab 03 — SpeedRunEthereum Challenges 0–5

Individual part of Lab 03: complete challenges 0–5 on [speedrunethereum.com](https://speedrunethereum.com/).
Each folder is a standalone [Scaffold-ETH 2](https://scaffoldeth.io) project (Hardhat flavor) created with
`npx create-eth@2.1.0 -e challenge-<name> -s hardhat`.

| # | Challenge | Folder | Main contract(s) | Local tests |
|---|-----------|--------|------------------|-------------|
| 0 | Tokenization (NFT) | [`challenge-tokenization`](./challenge-tokenization) | `YourCollectible.sol` | 3/3 ✅ |
| 1 | Crowdfunding | [`challenge-crowdfunding`](./challenge-crowdfunding) | `CrowdFund.sol` | 13/13 ✅ |
| 2 | Token Vendor | [`challenge-token-vendor`](./challenge-token-vendor) | `YourToken.sol`, `Vendor.sol` | 13/13 ✅ |
| 3 | Dice Game | [`challenge-dice-game`](./challenge-dice-game) | `RiggedRoll.sol` | 8/8 ✅ |
| 4 | Build a DEX | [`challenge-dex`](./challenge-dex) | `DEX.sol` | 12/12 ✅ |
| 5 | Oracles | [`challenge-oracles`](./challenge-oracles) | `WhitelistOracle.sol`, `StakingOracle.sol`, `OptimisticOracle.sol` | 81/81 ✅ |

## Deployments (Sepolia)

All contracts are verified on Etherscan.

| # | Challenge | Live app (Vercel) | Contract (Etherscan) |
|---|-----------|-------------------|----------------------|
| 0 | Tokenization | [23127354-tokenization.vercel.app](https://23127354-tokenization.vercel.app) | [`YourCollectible`](https://sepolia.etherscan.io/address/0x766771b30735c0397bff712af76bb14de6b99b37) |
| 1 | Crowdfunding | [23127354-crowdfunding.vercel.app](https://23127354-crowdfunding.vercel.app) | [`CrowdFund`](https://sepolia.etherscan.io/address/0x082556a7cdc70bb69e107789e5deb33fd38283a0) |
| 2 | Token Vendor | [23127354-token-vendor.vercel.app](https://23127354-token-vendor.vercel.app) | [`Vendor`](https://sepolia.etherscan.io/address/0x40f989245a7c1caae2ee697547317c371aa1b1a1) |
| 3 | Dice Game | [23127354-dice-game.vercel.app](https://23127354-dice-game.vercel.app) | [`RiggedRoll`](https://sepolia.etherscan.io/address/0x547ab0a71956271d3841693e3786dd6943d5c2ae) |
| 4 | DEX | [23127354-dex.vercel.app](https://23127354-dex.vercel.app) | [`DEX`](https://sepolia.etherscan.io/address/0x49b8b69e72df863742fd31b86b21c6f1434d4edc) |
| 5 | Oracles | [23127354-oracles.vercel.app](https://23127354-oracles.vercel.app) | [`WhitelistOracle`](https://sepolia.etherscan.io/address/0xa84093dd0ed126dd011e4f632898d52cf8585ce3), [`StakingOracle`](https://sepolia.etherscan.io/address/0xf0234287589b0343ba11a14bbc3c1b35b8069b07), [`OptimisticOracle`](https://sepolia.etherscan.io/address/0x5a5e503cbd11d1fd97d6edd4d874df732006da13) |

## What was implemented

- **0 – Tokenization**: ERC-721 collectible (`ERC721Enumerable` + `ERC721URIStorage`), mint / transfer via UI.
- **1 – Crowdfunding**: `contribute()` with balance tracking + `Contribution` event, `withdraw()` using
  checks-effects-interactions, `execute()` state machine (deadline + 1 ETH threshold → `FundingRecipient.complete()`
  or open withdrawals), `timeLeft()`, `receive()`, and the `notCompleted` side-quest modifier.
- **2 – Token Vendor**: GLD ERC-20 (1000 minted), `buyTokens()` at 100 GLD/ETH, owner-only `withdraw()`,
  `sellTokens()` using the `approve` → `transferFrom` pattern; buy/sell UI and event pages enabled.
- **3 – Dice Game**: `RiggedRoll` recomputes `keccak256(blockhash(n-1), diceGame, nonce) % 16` in the same
  transaction and only calls `rollTheDice()` when the roll is a winner (0–5); owner-only `withdraw()`.
- **4 – DEX**: constant-product AMM (`x * y = k`, 0.3% fee), `init`, `ethToToken`, `tokenToEth`,
  `deposit` / `withdraw` liquidity with LP shares.
- **5 – Oracles**: whitelist oracle (median of fresh `SimpleOracle` prices), staking oracle (ORA stake,
  bucketed reports, rewards, inactivity penalty, slashing of >10% outliers, exit after waiting period),
  optimistic oracle (assert → propose → dispute → decider settlement, rewards / refunds, state machine).

## Part 2 (group) — Challenge 4 deep dive

[`part2-dex/`](part2-dex/) extends the Part 1 DEX into **DEXv2** (slippage + deadline protection, ERC-20 LP token
with `MINIMUM_LIQUIDITY`, internal reserves, TWAP oracle, `ReentrancyGuard`) and measures each attack on v1 vs v2
(sandwich, oracle manipulation, a cross-function reentrancy found in v1 `withdraw()`, impermanent loss, gas).
33 tests pass; see [`part2-dex/README.md`](part2-dex/README.md). The group report source is in
[`report-part2/main.tex`](report-part2/main.tex).

## Run a challenge locally

```bash
cd challenge-<name>
yarn install
yarn chain     # terminal 1
yarn deploy    # terminal 2
yarn start     # terminal 3 → http://localhost:3000
yarn test      # run the checkpoint tests
```
