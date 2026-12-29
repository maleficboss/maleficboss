# Ayomide

Developer building wallet-safety and decision-support tools in JavaScript and TypeScript. Node and Express on the back end, React on the front, ethers v6 for Ethereum. Self-taught, shipping in public.

## Lead project

### Shipping disruption agent
[Live demo](https://maleficboss.github.io/shipping-disruption-agent/) · [Repo](https://github.com/maleficboss/shipping-disruption-agent)

When a security event hits a container ship's route, this builds a decision card for the people who have to make the call. The test case replays the Strait of Hormuz closure of 1 March 2026, using only what was public by then.

- Compares five options: continue, hold, divert, reroute or turn back
- Checks fuel, cost and risk for each one, then recommends a plan
- Drafts the messages, but a named person must approve each one and nothing is ever sent
- Labels every number with a source and date, or the word "assumed"

I led a team of three and built the card model, the card page, the approval service and the data pipeline. A teammate built the evaluation tests.

## Building now

### NAC, a wallet approval scanner
[Live](https://wallet-approval-scanner.onrender.com) · [Repo](https://github.com/maleficboss/wallet-approval-scanner)

Enter a wallet address and see the ERC-20 approvals it has given out, with unlimited approvals flagged.

- Express backend pulls approval logs with `eth_getLogs`, scanning the last 300 blocks in 10-block chunks
- Reads the live allowance, decimals and symbol for each token and spender pair
- Flags unlimited approvals (`MaxUint256` and max `uint96`)
- Server errors return a fixed message, never the raw provider response. I leaked an API key that way once, rotated it and closed the hole.
- Revokes an approval from the connected wallet, then re-reads the allowance and only reports success if it is zero
- React frontend, running on Sepolia for now

**Next:** a simulator that shows what a transaction will do before you sign it. I'm building that part after a run-in with a drainer contract.

## Shipped

### CoinScope
[Live](https://coinscope-j49d.onrender.com/) · [Repo](https://github.com/maleficboss/coinscope)

A live crypto dashboard on the CoinGecko API that tracks prices and market data in real time. Deployed on Render. Its 27-second demo was shared by a CoinGecko PM ([post](https://x.com/maleficboss/status/2074777038943137841)).

## Open source: Stellar (Drips Wave)

9 merged pull requests across 5 Stellar projects, November and December 2026.

- Astral Loom widgets: [interactive widget playground with a live theme editor](https://github.com/astral-loom/astral-loom-widgets/pull/221), [testnet funding button](https://github.com/astral-loom/astral-loom-widgets/pull/219), [zoom and long-text overflow fixes](https://github.com/astral-loom/astral-loom-widgets/pull/228), [race-condition tests](https://github.com/astral-loom/astral-loom-widgets/pull/223)
- StellarCred: [configurable backoff and jitter for Horizon and RPC polling](https://github.com/ToluLabs/StellarCred/pull/1134), [issuer signing key compromise runbook](https://github.com/ToluLabs/StellarCred/pull/1162)
- Zendvo: [DELETE endpoint to unlink a bank account](https://github.com/zendvolabs/zendvo/pull/498)
- AccessLayer: [key rental marketplace](https://github.com/accesslayerorg/accesslayer-client/pull/1362)
- LumenBazaar: [saved discovery searches with local-only privacy controls](https://github.com/LumenRoute/lumenbazaar-frontend/pull/138)

More in my [repositories](https://github.com/maleficboss?tab=repositories).

## Stack

- **Languages:** JavaScript · TypeScript · Python
- **Back end:** Node.js · Express · EJS · REST APIs
- **Front end:** React
- **Database:** PostgreSQL
- **Web3:** ethers v6 · Alchemy

## Connect

- Website: [maleficboss.vercel.app](https://maleficboss.vercel.app)
- X: [@maleficboss](https://x.com/maleficboss)
- LinkedIn: [maleficboss](https://linkedin.com/in/maleficboss)
- Telegram: [@malefic_boss](https://t.me/malefic_boss)
- Discord: maleficbos

Telegram @maleficboss (no underscore) and Discord maleficboss (two s's) belong to someone else, not me.

Open to freelance and contract work.
