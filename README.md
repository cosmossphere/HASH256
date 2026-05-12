# hash256-miner

> CLI miner for [HASH](https://hash256.org) — a browser-mined, post-quantum proof-of-work ERC-20 token on Ethereum mainnet.

```
╔═══════════════════════════════════╗
║  HASH256 CLI MINER  v1.0.0       ║
║  post-quantum PoW · Ethereum      ║
╚═══════════════════════════════════╝

┌ Mining State
  Era             1
  Epoch           42
  Reward/mint     100 HASH
  Difficulty      0x00000fffff…
  Your balance    250 HASH

┌ Starting miner
  Wallet          0xYour…Address
  Threads         8

  hashes 48,231  hashrate 12.40 KH/s  elapsed 4s
```

---

## How it works

The HASH puzzle (from the [whitepaper](https://hash256.org/whitepaper)):

```
challenge = keccak256(chainId ‖ contract ‖ miner ‖ epoch)
valid iff keccak256(challenge ‖ nonce) < currentDifficulty
```

1. The CLI fetches the per-wallet challenge from the contract on Ethereum mainnet.
2. N worker threads brute-force keccak256 in parallel until a valid nonce is found.
3. The nonce is submitted via `mine(nonce)` — the contract verifies, mints, and pays your wallet.
4. Epochs rotate every ~20 min; the miner auto-refreshes the challenge between rounds.

Challenges are **address-bound** — your solution can't be stolen from the mempool.

---

## Requirements

- Node.js ≥ 18
- An Ethereum wallet with a small amount of ETH for gas
- An Ethereum RPC URL (Alchemy, Infura, or a public endpoint)

---

## Installation

```bash
# Clone the repo
git clone https://github.com/yourname/hash256-miner.git
cd hash256-miner

# Install dependencies
npm install

# Copy config template
cp .env.example .env
# Edit .env with your RPC URL and private key
```

---

## Configuration

Edit `.env` (or pass flags directly):

```env
HASH_RPC_URL=https://eth.llamarpc.com   # Ethereum RPC endpoint
HASH_PRIVATE_KEY=0x...                  # Your wallet's private key
HASH_THREADS=8                          # CPU threads (default: all cores)
```

All options:

| Variable | Flag | Default | Description |
|---|---|---|---|
| `HASH_RPC_URL` | `--rpc` | llamarpc (public) | Ethereum RPC URL |
| `HASH_PRIVATE_KEY` | `--key` | — | Wallet private key |
| `HASH_THREADS` | `--threads` | all cores | CPU threads to use |
| `HASH_DRY_RUN` | `--dry-run` | `false` | Find nonces, skip submission |
| `HASH_CONTINUOUS` | `--continuous` | `true` | Keep mining after each mint |
| `HASH_MAX_MINTS` | `--max-mints` | `0` (unlimited) | Stop after N mints |
| `HASH_WAIT_RECEIPT` | `--wait-receipt` | `true` | Wait for tx confirmation |
| `HASH_GAS_LIMIT` | — | auto | Gas limit for `mine()` tx |

---

## Usage

### Start mining

```bash
# Using .env config
npm start

# Or with flags
node src/cli.js mine --rpc https://eth.llamarpc.com --key 0xYourKey --threads 4

# Dry-run: find nonces but don't submit
node src/cli.js mine --dry-run
```

### Check mining state

```bash
# Current era, difficulty, reward, etc.
node src/cli.js status

# Include your challenge + balance
node src/cli.js status --address 0xYourAddress
```

### Check HASH balance

```bash
node src/cli.js balance 0xYourAddress
```

### Help

```bash
node src/cli.js --help
node src/cli.js mine --help
```

---

## Multi-threaded mining

By default the miner uses **all available CPU cores**, each worker searching a disjoint nonce prefix range. On an 8-core machine:

```
Worker 0 → nonces starting with 0x00…
Worker 1 → nonces starting with 0x01…
…
Worker 7 → nonces starting with 0x07…
```

The first worker to find a valid nonce wins; all others are terminated immediately.

To limit CPU usage:

```bash
node src/cli.js mine --threads 2
```

---

## Security

⚠️ **Your private key is sensitive.** 

- Store it in `.env` (which is git-ignored).
- Never commit `.env` to version control.
- Consider using a dedicated mining wallet with only enough ETH for gas.
- For high-security setups, consider using a hardware wallet via WalletConnect and submitting found nonces manually.

---

## Contract

| | |
|---|---|
| Token + hook + miner | [`0xAC7b5d06fa1e77D08aea40d46cB7C5923A87A0cc`](https://etherscan.io/address/0xAC7b5d06fa1e77D08aea40d46cB7C5923A87A0cc) |
| Chain | Ethereum mainnet (chainId 1) |
| Hard cap | 21,000,000 HASH |
| Base reward | 100 HASH/mint (halves every 100,000 mints) |
| Difficulty retarget | Every 2,016 mints |
| Target rate | 1 mint/minute globally |

---

## License

MIT
