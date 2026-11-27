# Blockchain Institute of Technology

Historical archive of the Blockchain Institute of Technology's 2018 Ethereum course materials and token experiments.

This public monorepo was assembled in November 2026 from the former [`blockchain-institute-of-technology`](https://github.com/blockchain-institute-of-technology) GitHub organization. Each project was imported with `git subtree add` (no squash), so the original commit history, authors, and dates are preserved.

The work is a snapshot of Truffle 4 / Solidity / web3 / CircleCI classroom projects from April–August 2018. It is not maintained, and it will not run as-is on a current Node or Truffle toolchain. Several trees also committed `node_modules` and build artifacts, which is why some directories are large.

## Monorepo layout

| Path | What it is | Source repo | Source tip |
| --- | --- | --- | --- |
| `courses/intro-smart-contracts/` | Course materials for *Introduction to Ethereum, Blockchain and Smart Contracts*: syllabus plus Node, web3, and Hello World Truffle modules. | `Intro_Smart_Contracts` | `46757b9a` |
| `examples/fixed-supply-erc20/` | Tutorial for a fixed-supply ERC-20 with Truffle, OpenZeppelin, and CircleCI. The sample token is named Anypay (`ANY`). | `FixedSupplyBasicERC20` | `2ce41f7d` |
| `examples/ico-coin/` | Demo ICO: a crowdsale token contract plus a React / webpack UI to buy tokens from the browser. The `WebUI` branch was already merged into `master`. | `ICOCoin` | `a7c87dfa` |
| `examples/employee-agreement/` | Experiment in an on-chain employment agreement whose pay was tied to ETH/USD and gold prices via the Oraclize oracle. | `EmployeeAgreement` | `a5c5eaf3` |
| `examples/oracle-example/` | Short tutorial: a Solidity contract that tracks the ETH price in USD using Oraclize. | `OracleExample` | `598e27c8` |
| `examples/world-jukebox/` | Jukebox contract where people bid ether to queue tracks, plus a Jupyter notebook on payout distribution. | `WorldJukeBox` | `4eff7c59` |
| `examples/mintable-token/` | Truffle project with `BIToken.sol`, tests, and a Ropsten deploy from CircleCI. This is the only original project in the org authored entirely by Steven Zeiler. | `mintable-token` | `3dd22a2c` |
| `examples/mintable-token-skeleton/` | One-commit starter for a mintable ERC-20 intended for Ethereum mainnet and a Trezor. Precursor to `examples/mintable-token/`. | `MintableToken` | `3061ae92` |
| `examples/bit-token/` | BIT token and crowdsale (`BITToken.sol`, `BITTokenCrowdsale.sol`). The 2018 README describes a fundraise of 2 BIT per ETH toward a permanent building on the New Hampshire seacoast, with a cap of 25,000 ETH. | `BIT-Token` | `15aaad24` |
| `examples/bit-token-test/` | Test bed for the BIT crowdsale: token, airdrop, redemption and refund flow, with Ropsten and later mainnet migration notes. | `BITTokenTest` | `849c7939` |
| `examples/bit-named-robot/` | Truffle “named robot” contract and a small web3 library. Imported from a fork of [brandonbryant12/BitNamedRobot](https://github.com/brandonbryant12/BitNamedRobot) that was 4 commits ahead and 2 behind its upstream `master`. | `bit-named-robot` | `e2adeae1` |

## Preserved branches

`main` carries every imported `master` (the default branch of all 11 source repos). Unique commits from `bit-named-robot`'s extra branches are kept as:

| Branch in this repo | Source branch | Tip |
| --- | --- | --- |
| `bit-named-robot/circle-docker` | `circle-docker` | `f96556bf` |
| `bit-named-robot/newName` | `newName` | `9719dae5` |
| `bit-named-robot/ropston` | `ropston` | `87cbd999` |
| `bit-named-robot/web3` | `web3` | `090c5dec` |

Those branches are the original project trees (files at the repo root), not prefix-shifted copies under `examples/bit-named-robot/`. The `web3` work was merged into `master` and is also present in the subtree on `main`.

## What was not imported

- **`handcash-connect-sdk-js`** — an unmodified fork of the still-active [HandCash/handcash-connect-sdk-js](https://github.com/HandCash/handcash-connect-sdk-js). Both of its branches (`master`, `cicd/integrateWebpack`) already exist upstream. The published package is [`@handcash/handcash-connect`](https://www.npmjs.com/package/@handcash/handcash-connect).
- **[stevenzeiler/BIT-circleci](https://github.com/stevenzeiler/BIT-circleci)** — a one-commit CircleCI + Solidity demo created the same morning as the original org. It already lived under this account and was left in place.
- **[stevenzeiler/BitNamedRobot](https://github.com/stevenzeiler/BitNamedRobot)** — a stale personal fork of the org's `bit-named-robot` (14 commits behind the tree imported here). Also left in place.

## Contributors

Most of the original commits are by [Brandon Bryant](https://github.com/brandonbryant12) (`brandonbryant12`). [Greg Dubela](https://github.com/GregDubela) contributed to `bit-named-robot` and `ICOCoin`. Steven Zeiler merged pull requests on `bit-named-robot` and wrote both commits in `mintable-token`.

A few early classroom commits are authored as “Mike Hearn” or “Gavin Andresen” from local iMacs (`Mikes-iMac.local`, `BIT1s-iMac.local`). Those are local git identities on lab machines, not GitHub accounts for those people.

The npm package [`bit-named-robot@1.0.0`](https://www.npmjs.com/package/bit-named-robot) was published by Brandon on 30 April 2018 from git commit `e2adeae1`, the same tip imported into `examples/bit-named-robot/`.

## Historical context

These projects used the 2018 Ethereum teaching stack: Truffle, Ganache, OpenZeppelin Solidity, web3.js, CircleCI, and (in a couple of examples) Oraclize. Ropsten is long gone; mainnet addresses and transaction hashes recorded in migrations are historical notes, not a claim that any sale or token is still operated.

Treat this as an archive. Do not reuse sample keys, mnemonics, or `.env` files if you find them in the trees. Some package names in the original `package.json` files are accidental or empty (for example `FixedSupplyBasicERC20` was published locally as `ls`).

## License

Individual projects did not declare a license, except the dropped HandCash fork (MIT, Copyright (c) 2020 HandCash). Copyright remains with the original authors of each tree.
