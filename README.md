# ⚛️ Quantum Satoshi Guesser

### The Quantum Search for Satoshi Nakamoto's Lost Bitcoin Keys

A quantum-inspired cryptographic experiment exploring the search for Satoshi Nakamoto's Bitcoin private keys.

**21,954 target wallets. 256-bit cryptographic keyspace. Astronomically improbable odds.**

Quantum Satoshi Guesser combines elliptic-curve cryptography, probabilistic search techniques, quantum-computing concepts, and Bitcoin address verification to create an interactive experiment in the search for Satoshi Nakamoto's legendary Bitcoin wallets.

Every spin generates a cryptographically random 256-bit candidate, derives its corresponding Bitcoin public key and address using the secp256k1 elliptic curve, and checks the result against a curated collection of approximately 22,000 Patoshi-pattern coinbase addresses and the Bitcoin genesis address.

If a generated candidate derives an address matching one of the targets, the candidate is mathematically verified as the private key controlling that address.

No blockchain connection. No centralized server. No external API.

Just cryptography, probability, and an extraordinarily large search space.

---

## ⚛️ Quantum Computing Meets Bitcoin Cryptography

Bitcoin's security relies on elliptic-curve cryptography and the mathematical difficulty of deriving a private key from its corresponding public key.

Quantum computing introduces a fundamentally different computational paradigm.

Quantum algorithms such as Shor's algorithm theoretically threaten elliptic-curve cryptography by offering a polynomial-time approach to solving the discrete logarithm problem on sufficiently powerful fault-tolerant quantum computers.

Grover's algorithm also provides a theoretical quadratic speedup for unstructured search.

Quantum Satoshi Guesser explores these concepts through an interactive cryptographic search experiment.

**The underlying implementation currently performs classical cryptographic key generation and verification. It does not claim to run on quantum hardware or execute Shor's or Grover's algorithms.** The quantum-computing component is conceptual and exploratory, illustrating the relationship between quantum computation, cryptographic security, and Bitcoin's keyspace.

### The Cryptographic Pipeline

```text
     QUANTUM COMPUTING CONCEPTS
                 │
                 ▼
       Probabilistic Search
                 │
                 ▼
       256-bit Random Candidate
                 │
                 ▼
           secp256k1
         Elliptic Curve
                 │
                 ▼
          Public Key
                 │
                 ▼
             HASH160
       RIPEMD160(SHA256)
                 │
                 ▼
         Base58Check
        Bitcoin Address
                 │
                 ▼
      SATOSHI WALLET DATABASE
                 │
          ┌──────┴──────┐
          ▼             ▼
        MISS           MATCH
          │             │
          ▼             ▼
      Next Spin     Private Key
                    Mathematically
                      Verified
```

Every generated candidate is a potential Bitcoin private key. The resulting address is deterministically derived from that candidate and checked against the target dataset.

A successful match would establish control of the corresponding wallet, assuming the target address and key derivation are correctly represented.

---

## 🔬 How It Works

The application uses a locally bundled dataset of Satoshi-attributed Bitcoin addresses.

At build time, the following data is generated:

1. **Quantum Search Dataset:** A Bloom filter containing the target wallet HASH160 values, approximately 135 KB, for rapid membership checks.
2. **Cryptographic Wallet Index:** A sorted binary table containing HASH160 values and associated BTC balances, approximately 615 KB, loaded lazily when the Bloom filter reports a possible match.
3. **Bitcoin Price Snapshot:** A locally stored BTC/USD reference price and snapshot date.

The search process:

1. Generate a cryptographically random 256-bit candidate.
2. Derive its secp256k1 public key.
3. Calculate HASH160.
4. Convert the result into a Bitcoin P2PKH address.
5. Check the HASH160 against the local Bloom filter.
6. If a potential match occurs, load the sorted wallet table and verify the exact hash.
7. Retrieve the corresponding wallet balance.

Everything runs locally in the browser.

**No node connection. No external API. No telemetry. No centralized verification server.**

---

## 🎰 Features

- **Two Search Modes:** Classic three-reel interface with success/failure indicators, or realistic mode displaying all 64 hexadecimal characters of the candidate private key.
- **Quantum-Themed Interface:** Cryptographic search presented through a quantum-inspired slot-machine experience.
- **No-Delay Mode:** Skip animations and execute spins synchronously, with approximately 2,500 spins/second benchmark throughput.
- **Autonomous Search:** Automatically chains candidate generations. 250 ms between spins normally, reduced to 16 ms when no-delay mode is enabled.
- **Live Cryptographic Dashboard:** Displays the target wallet count, total BTC, USD-equivalent jackpot, probability per spin, and BTC price snapshot date.
- **Verified Match Interface:** Displays the matched Bitcoin address, WIF private key, wallet balance, USD equivalent, and a copy button.
- **Quantum-Inspired Probability Visualization:** Makes the astronomical search space and theoretical quantum-computing concepts part of the experience.
- **Developer Testing Mode:** Append `?devwin=1` to force a simulated genesis-address match and test the winning interface. The displayed WIF is randomly generated and does not unlock the genesis wallet.
- **Synthesized Audio:** Lever clicks, reel-stop ticks, losing sounds, and winning arpeggios generated using the Web Audio API.
- **Keyboard Support:** Press Space to initiate a spin.
- **Client-Side Architecture:** No backend, database server, API dependencies, or blockchain connectivity required.

---

## ⚡ Quick Start

Requires Node.js 22 or newer.

```bash
npm install

npm run dev
# http://localhost:5173
```

The `predev` hook regenerates:

- `public/data/satoshi-bloom.bin`
- `public/data/satoshi-wallets.bin`
- `public/data/wallet-stats.json`

All artifacts are generated from `data/wallets.csv` whenever development starts.

### Production Build

```bash
npm run build
npm run preview
npm test
```

---

## 🧬 Project Architecture

```text
QuantumSatoshiGuesser/
│
├── index.html
│
├── src/
│   ├── main.js
│   │
│   ├── game/
│   │   ├── crypto.js
│   │   ├── bloom.js
│   │   ├── wallet-table.js
│   │   ├── wallets.js
│   │   └── spin.js
│   │
│   ├── ui/
│   │   ├── log.js
│   │   ├── slot-classic.js
│   │   ├── slot-realistic.js
│   │   └── win-dialog.js
│   │
│   ├── audio/
│   │   └── audio.js
│   │
│   └── styles/
│       ├── main.css
│       └── slot.css
│
├── data/
│   └── wallets.csv
│
├── scripts/
│   ├── fetch-patoshi.js
│   ├── build-wallet-set.js
│   └── bench-spin.js
│
├── public/
│   ├── data/
│   └── audio/
│
├── tests/
│   ├── crypto.test.js
│   ├── wallets.test.js
│   └── spin.test.js
│
├── PLAN.md
└── package.json
```

### Core Components

| Component | Function |
|---|---|
| `crypto.js` | Private key generation, secp256k1 derivation, HASH160, P2PKH and WIF |
| `bloom.js` | Bloom filter serialization, membership checks and insertion |
| `wallet-table.js` | Sorted binary wallet index and binary search |
| `wallets.js` | Lazy loading and exact wallet verification |
| `spin.js` | Candidate generation and one-spin execution |
| `main.js` | Application entry point, audio and game loop |
| `slot-classic.js` | Three-reel interface |
| `slot-realistic.js` | 64-character hexadecimal key display |
| `win-dialog.js` | Match modal, confetti and clipboard functionality |

---

## 🏦 The Satoshi Wallet Dataset

The canonical dataset is maintained in:

`data/wallets.csv`

Format:

```csv
# comments and blank lines supported
address,balance_btc[,note]

1A1zP1eP5QGefi2DMPTfTL5SLmv7DivfNa,50.0,Genesis
12c6DSiU4Rq3P4ZxziKxzrL5LmMBrzjrJX,50.0
1HLoD9E4SDFFPDiYfNYnkBLQ85Y51J3Zb1
```

The documented dataset contains:

- **21,954 unique addresses**
- **21,953 Patoshi-pattern coinbase addresses**
- **1 Bitcoin genesis address**
- **1,097,702.49 BTC** in attributed balances

These are curated attributions, not proof that every listed wallet belongs to Satoshi Nakamoto.

### Dataset Source

The application uses the curated dataset distributed by:

[bensig/patoshi-addresses](https://github.com/bensig/patoshi-addresses)

Originally associated with research by Sergio Demian Lerner and subsequent curation by Jameson Lopp.

The fetch script:

1. Downloads the upstream CSV.
2. Decodes uncompressed P2PK public keys.
3. Derives their corresponding P2PKH addresses.
4. Aggregates duplicate addresses.
5. Adds the genesis address as a supplementary target.
6. Generates a sorted CSV for the application.

### Regenerating the Dataset

```bash
npm run fetch:patoshi
npm run build:wallets
```

### Build-Time Artifacts

| File | Format | Size |
|---|---|---:|
| `satoshi-bloom.bin` | Bloom filter, m = 1,078,320 bits, k = 30 | 135 KB |
| `s
