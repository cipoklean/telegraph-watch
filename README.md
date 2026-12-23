# Telegraph Watch

**Watch on-chain and filing facts from your own wallet, and check every paid answer on the Telegraph node.**

> A page that says "we have users" asks for trust. This one lists receipts, reads each one back from the Telegraph node in your browser, and shows which wallet paid. Today it lists six receipts, all paid by the project's own wallets, and none from anyone else.

- **Live page:** https://cipoklean.github.io/telegraph-watch/
- **Run the watch yourself:** [telegraph-purse/usecases/telegraph-watch](https://github.com/cipoklean/telegraph-purse/tree/main/usecases/telegraph-watch)
- **Track:** Telegraph Hackathon Season II Part 2, Missions [#202](https://github.com/telegraphprotocol/bounties/issues/202) and [#266](https://github.com/telegraphprotocol/bounties/issues/266)
- **Network:** Telegraph testnet, test USDC on Ethereum Sepolia. No real money moves.

## Why This Matters

- The Telegraph test node listed [2,672 miners](https://devnode.telegraphprotocol.com/engine/v1/miners) on 23 December 2026. A service is only useful if someone pays for its answers.
- The node publishes a record for each paid delivery, with the payer, the miner and the amount. That makes usage checkable, so this page checks it instead of claiming it.

## How It Works

```text
your config (pack.json)      what to watch, thresholds, which miners
        |
        v
telegraph-purse              spending caps, your wallet, one bounded tick
        |  about $0.01 test USDC per question
        v
Telegraph node               routes to a miner, settles, records the delivery
        |
        v
receipt { epoch, hash }
        |
        v
this page                    GET /v1/blocks/{epoch}/deliveries/{hash}
                             -> payer, miner, intent, amount
                             -> "project wallet" or "other wallet"
```

There is no backend. The page reads `receipts.json`, then asks the node about each entry.

## Architecture & Capability Mapping

| Part | What it does |
|---|---|
| [`usecases/telegraph-watch`](https://github.com/cipoklean/telegraph-purse/tree/main/usecases/telegraph-watch) | The six watches and their thresholds |
| [`telegraph-purse`](https://github.com/cipoklean/telegraph-purse) | Pays for each answer inside per-call, daily and rolling caps; also an MCP server |
| `plumbline-chain` (miner 6355) | Gas, wallet balance, TVL, token supply and validator answers |
| `plumbline-edgar` (miner 6392) | SEC filing answers |
| `index.html` | Reads each receipt back from the node and labels the payer |
| `receipts.json` | The receipts to check, and which wallets belong to the project |

The pack asks the two Plumbline miners first because the same author runs them. You can point any watch at any miner in `pack.json`.

## Try It in 5 Minutes

**Check the receipts (no install):** open the [live page](https://cipoklean.github.io/telegraph-watch/) and follow the link on any row to its record on the node. You can also paste any epoch and receipt hash into the check form.

**Run the watch on your own wallet (Node 20+):**

```bash
git clone https://github.com/cipoklean/telegraph-purse.git && cd telegraph-purse
npm ci && npm run build
npm run setup            # burner wallet in .env, mints test USDC
npm run deposit -- 2     # one-time deposit; paid questions fail without it
node scripts/fleet-watch.js --config usecases/telegraph-watch/config/pack.json --dry-run
node scripts/fleet-watch.js --config usecases/telegraph-watch/config/pack.json
```

`setup` needs a little Sepolia ETH in the new wallet to mint. If it has none, it prints the address to fund, and you run it again.

## Safety, Privacy & Guardrails

1. Testnet only. Use the burner wallet that `setup` creates, never a wallet that holds real funds.
2. Your key stays in your local `.env`. This page never asks for a wallet or a key.
3. A receipt shows which wallet paid. It does not prove that a different person controls that wallet, and the page says so.
4. If the node does not answer, the page says "not verified". It does not fall back to a saved result.
5. Nothing is scheduled for you. A recurring run is your own cron job, inside the caps you set.

## Engineering Highlights

- All six receipts were read back from the node on 23 December 2026: five answered by miner 6355 and one by 6392, at $0.01 test USDC each, in epoch 237.
- Remote values are written with `textContent`, never as HTML.
- The page is static: no build step, no dependencies to install, no analytics.

## Repository Structure

```text
index.html       the page and its verification script
receipts.json    receipts to verify, node address, project wallets
assets/          page styles and motion scripts
favicon.svg
share.jpg
```

## Local Development & Verification

```bash
python3 -m http.server 8080     # then open http://localhost:8080
curl -s https://devnode.telegraphprotocol.com/v1/blocks/237/deliveries/0x699d68435de110e6e1398f4b46bb7aa4e848b3aafb492e498789c74263f0e65c
```

## Disclaimer

An independent hackathon project, not an official Telegraph product. Testnet results are not production usage.
