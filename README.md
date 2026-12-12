# Ayomide

Developer building wallet-safety tools in JavaScript and smart contracts in Rust/Soroban on Stellar. Node and Express on the back end, React on the front, ethers v6 for Ethereum. Self-taught, shipping in public.

## Open source: Stellar (Drips Wave)

13 pull requests merged across 9 Stellar projects, Nov 21 to Dec 8, 2026.

**Soroban contracts (Rust)**
- TrusTrove: [maximum time-to-maturity funding rule](https://github.com/TrusTrove/TrusTrove-contract/pull/1219), [proptest that rejects out-of-range discounts](https://github.com/TrusTrove/TrusTrove-contract/pull/1225), [deterministic test seed reporting](https://github.com/TrusTrove/TrusTrove-contract/pull/1224)
- Support Me: [validate admin proposals at proposal time](https://github.com/ssupportme/support-me/pull/591), [remove dead initialize entrypoints](https://github.com/ssupportme/support-me/pull/589)
- Ballast: [require strictly increasing margin thresholds](https://github.com/DevTobis/ballast/pull/1156)
- AccessLayer: [storage key registry with collision, golden and lint tests](https://github.com/accesslayerorg/accesslayer-contracts/pull/1335)

**SDKs and tooling**
- StellarCred: [configurable backoff and jitter for Horizon and RPC polling](https://github.com/ToluLabs/StellarCred/pull/1134), [issuer signing key compromise runbook](https://github.com/ToluLabs/StellarCred/pull/1162)
- Prism: [what-if re-simulation CLI command](https://github.com/Toolbox-Lab/Prism/pull/538)

**Apps**
- Zendvo: [DELETE endpoint to unlink a bank account](https://github.com/zendvolabs/zendvo/pull/498)
- AccessLayer: [key rental marketplace](https://github.com/accesslayerorg/accesslayer-client/pull/1362)
- LumenBazaar: [saved discovery searches with local-only privacy controls](https://github.com/LumenRoute/lumenbazaar-frontend/pull/138)

## Building now

### Wallet Approval Scanner
[Live](https://wallet-approval-scanner.onrender.com) · [Repo](https://github.com/maleficboss/wallet-approval-scanner)

Enter a wallet address and see every ERC-20 approval it has given out, with unlimited approvals flagged.

- Express backend pulls approval logs with `eth_getLogs`, scanning the last 300 blocks in 10-block chunks
- Reads the live allowance, decimals and symbol for each token and spender pair
- Flags unlimited approvals (`MaxUint256` and max `uint96`)
- Server errors return a fixed message, never the raw provider response. I leaked an API key that way once, rotated it and closed the hole.
- React frontend, running on Sepolia for now

**Next:** wallet connect, then a simulator that shows what a transaction will do before you sign it. I'm building that part after a run-in with a drainer contract.

## Shipped

### CoinScope
[Live](https://coinscope-j49d.onrender.com/) · [Repo](https://github.com/maleficboss/coinscope)

A live crypto dashboard on the CoinGecko API that tracks prices and market data in real time. Deployed on Render. Its 27-second demo was shared by a CoinGecko PM ([post](https://x.com/maleficboss/status/2074777038943137841)).

More in my [repositories](https://github.com/maleficboss?tab=repositories).

## Stack

- **Languages:** JavaScript · TypeScript · Rust
- **Back end:** Node.js · Express · EJS · REST APIs
- **Front end:** React
- **Database:** PostgreSQL
- **Web3:** Soroban (Stellar) · ethers v6 · Alchemy

## Connect

- X: [@maleficboss](https://x.com/maleficboss)
- LinkedIn: [maleficboss](https://linkedin.com/in/maleficboss)
- Telegram: [@malefic_boss](https://t.me/malefic_boss)
- Discord: maleficbos

Telegram @maleficboss (no underscore) and Discord maleficboss (two s's) belong to someone else, not me.

Open to freelance and contract work.
