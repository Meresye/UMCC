<div align="center">

<img src="https://i.ibb.co/BVxGwmLj/favicon.png" alt="UMCC Logo" width="112" height="112" />

# UMCC — Universal Mathematical Compression Codec

**A deterministic, integer-only, 100% lossless compression codec, container specification, high-density Unicode encoder, and offline browser research laboratory.**

[![Version](https://img.shields.io/badge/UMCC-v1.0.0-0EA5E9?style=flat-square)](#specification--documentation)
[![Unicode](https://img.shields.io/badge/Unicode-15.1.0%20Frozen-10B981?style=flat-square)](#unicode-representation-layers)
[![Architecture](https://img.shields.io/badge/Core-Deterministic%20Integer%20Math-6366F1?style=flat-square)](#design-principles)
[![Reversibility](https://img.shields.io/badge/Exact%20Mode-100%25%20Bit--Exact-22C55E?style=flat-square)](#real-world-compression-example)
[![Dependencies](https://img.shields.io/badge/Runtime%20Dependencies-Zero-64748B?style=flat-square)](#quick-start)

[Architecture](#-architecture--pipeline) •
[Live Example](#-real-world-compression-example) •
[Strategies](#-compression-strategies-0x000x0b) •
[Unicode Lab](#-unicode-representation-layers) •
[Quick Start](#-quick-start) •
[Benchmarks](#-empirical-benchmarks) •
[Docs](#-specification--documentation)

</div>

---

## What is UMCC?

**UMCC** stands for **Universal Mathematical Compression Codec** (`v1.0.0`).

It is a proprietary-format, language-independent compression standard and interactive research workspace engineered around strict mathematical determinism:

- **100% Exact Reversibility:** Guaranteed `decode(encode(bytes)) === bytes` in Exact Mode via mandatory round-trip verification and raw fallback (`0x00`).
- **Deterministic Integer Arithmetic:** Zero floating-point math in entropy coders, probability tables, range coders, or transformations—producing identical bitstreams across x86, ARM, Node.js, and WebAssembly/Browser engines.
- **MDL Global Optimization:** Automatically evaluates multiple compression engines under **Minimum Description Length (MDL)** accounting (`header + payload + representation cost`) to choose the true minimal output for the selected target (`codepoints`, `binary_bytes`, `utf8_bytes`, `utf16_units`, or `balanced`).
- **High-Density Unicode Transport:** Packs compressed containers into verified disjoint Unicode 15.1.0 scalar tables (`U12`–`UMAX`) as well as ASCII-safe `Base91`, `Base85`, `Base64URL`, and `Hex`.
- **Completely Offline & Zero Backend:** No servers, databases, telemetry, external APIs, or CDN dependencies.

### Fundamental Engineering Priority Order

```text
REVERSIBILITY  >  INTEGRITY  >  COMPRESSION  >  UNIVERSALITY  >  PERFORMANCE  >  APPEARANCE
```

---

## Real-World Compression Example

The example below demonstrates compressing a **3,257-byte** mixed configuration JSON containing randomized high-entropy keys, random tokens, numeric fields, IP addresses, paths, booleans, and recurring configuration values into a **792-symbol** reversible Unicode payload.

### Before Compression — Original JSON (`3,257 bytes` · `3,257 symbols`)

```json
{
  "esXPVjeTqs677": "3xPB3xH4niNfdG03DvF0340ELR",
  "ssl": "8zI49BvdP73rc93Q1Wpgr3ik5G69aAn5Qr70wf",
  "mX5TJur87PNBk4": "error",
  "QAZt2aGFqil2ov1x": "0.0.0.0",
  "ssl_2": "DNqED1b0VSkV",
  "V5ddJWDp7PUzlIC": "EAMvj3CeXwvhwnfWKz9gjHJ1cSkxQQ1YFtC14twwF",
  "vAjlzxV": 300,
  "p2CIVukWR2jTjd": "b7Lz1AZ83TZ8hxhxOXuHlV",
  "threads": "true",
  "KWDLDo4STsZc": 300,
  "fdO7AL": "rjwR84rBZDtAtXRThF5XiUbsNujqZv",
  "cert": 742958,
  "port": 60,
  "WH49MR1g2idRR": 371393,
  "mNto9PXd2Kbfc": "0.0.0.0",
  "retries": false,
  "retries_2": "0.0.0.0",
  "password": true,
  "buffer_size": "GQoYLFqGu9fCHFns8x4ua",
  "max_retries": "2rGbab2tKogCFXvgbqa0",
  "4Xl1yriY": "redis://localhost:6379",
  "chunk_size": false,
  "Xn6YyKIJc": "w6iT67Hy4H0OWUloRW6sGzoEodl2DloiH9TwjxgBzPqK",
  "compression": "auto",
  "4OxLhTPCZq": 431937,
  "encoding": "dpgdFlKwoeIi7wtmUiyIra0Batw",
  "bmMElYe2": "staging",
  "queue_size": "NsYiCdq8SUjWyUo1iKnzs",
  "format": 60878,
  "uWhw0D6ZUpdHL": 597215,
  "enabled": 28537,
  "enabled_2": true,
  "ru3vI2Q27": "yCgsYgf9B1yTUgF5yPdUGECdP78Vxh77WD3s5Y4AMhK4OCC",
  "buF9Vhyng": 163595,
  "cert_2": false,
  "O6QxRIRy": false,
  "4HeHUD4LL1iFmwN": true,
  "key": "AWduYP5JBzNPxZZO90ZgI",
  "database": "7zPMWcyXP5FuAyuQvTtxzhdJb4bdjDB9oR5gN",
  "rzpfL0OQ2": "4YasgWmdHZHxKX9CMOc95SJ6DJ8",
  "format_2": "pSEKXFpVTfEAbLIo94GXmuXWSXC0b8WAdpi9XQV0ORfoi",
  "xj9CUr2oJJhgKRz": 152418,
  "enabled_3": "ZRnuiiP9a4NcSV1g49bJtQ5DuvAwG3q",
  "QszLD21GnyEx4unP": "production",
  "3p7cMpCru14Um5": false,
  "rate_limit": false,
  "hIGrjN": 65536,
  "9MZ7F": "warn",
  "cpu_limit": 3600,
  "enabled_4": 100,
  "au0pzlZR4X03": 849395,
  "algorithm": 625972,
  "buffer_size_2": 879017,
  "vYO7DYVqPIwu": "qJFA9XHJNEqvdiy096ygQmcKAnazwI2Zpsx4IEnWfJW0",
  "max_connections": "C0JrHw7UkdASkSGTT8CF8PnFjIFeJrTrVyTUfZ",
  "compression_2": 4096,
  "1UoopN4eFmaBv": "localhost",
  "8qeuDdvOOWVoCfD6": 301298,
  "mode": 860599,
  "NABXCEa2JNmq6a": "localhost",
  "path": false,
  "format_3": 613726,
  "0k96ankdUQYgO": 1024,
  "qszr85Ng4oY0": "production",
  "STFDo8c8SDf": 380854,
  "host": "zQxFv2r0KevE9tqHlrUh9Xui3DwsHt517heiTT",
  "max_retries_2": "/var/log/app.log",
  "Hqar1Kpaol7S4x": "utf-8",
  "ttl": "0.0.0.0",
  "port_2": true,
  "5wjJsM": "PpzFHVY8Dm0WhzSR",
  "Lr0N7JmrZDYz": "debug",
  "rG9hgHNzKTnnFk": "YWVNYTCPH8IqbIM8WDFHqkVYYOVqX35MgWWARw2CUEu",
  "debug": "production",
  "jZuylyOhRRqFMR5m": 10,
  "WknSvfpgOE": "vpKCgw4jPmKSKn8DG4neIcGw3LCiaH",
  "MMDfBe": 512,
  "cache_size": 1,
  "chunk_size_2": 635862,
  "encoding_2": "v0i45ulMm3YRbYbXOGNim1VTzJ",
  "password_2": false,
  "EOWg0BO2kKgfR": "e00h6LfQvem2G6uzcu",
  "xgfF9FXBhE45": "lv79izMBgQlikGvxqv7ukztUNpU",
  "backoff": true,
  "max_retries_3": "WqA3IefMPGFJYggLQkZ7rxY7tSSOryHg",
  "Ev9jS7EZmatXlMZ": "J4AkIiab4MqmtkHSs7AC2x",
  "batch_size": false,
  "ttl_2": "redis://localhost:6379",
  "ozrtV69": "nWr3CJ7CUGP2wXVo3wV9fiL79sMrT6O5IpNS",
  "w30KLYP": "hfa0c2x8FgzArTMhucDPzx6oy0GDi0OcsHEFLGtFNCAxY9U",
  "backoff_2": "DnKGWTJjRd2HSv8cG2F1mOLlMD1EjX3MfBYhjNpFexwbHgv",
  "wmn9e77K3zgztl": "lwuMuyIbHQa6hG5uOsB2Vo7z6vOZmUH",
  "strategy": 300,
  "endpoint": "/etc/config",
  "5GEMxrW8": 625994,
  "MqMINYL2": 512,
  "timeout": 426818,
  "workers": "xq1GVQAWLpcGr6FrTV0th"
}
```

### After Compression — Encoded UMCC Payload (`792 codepoints` · Excerpt & Accounting)

```text
⠟𦭟𬶏𨯺𡰪⼴𗿚𡚜𞤣ස𥻴𧑔𬛐런𤉽𨶠ᥕ𒇂𥎲𔁒偽헑擧𓏩蘡𘕐𫏇藰𩿣𰫁𧄭𘛆竎𥗷𫈒᎘𑇒𘰿𮀃交𢂅᭺𦠰㮢𩤓𫫄𪉯𓯉👟𦤵艆𗨠𧙶⍰𲂑𲖪떯瘌𜲡𤍭趩䞻𓜖䯜𡕓蜏𱣭淢𢇥𬹫𓕤햊𧻑㺅𗆜ྮ𐠐쩕𭟤ኞ𡆀𥅓𡆝𦢱𥧡͕𢻾𠶰𲥠࿎ﻎ𔘀멪畢𩰕饊늜Ⲡ㼥𧤇𭊄𩁆𢏙◎𓮚𘋽◊剜𬚞𲔹𩿅𣣸𒂳𥐩ȁ ... (792 codepoints total)
```

> Notice the leading Braille prefix character `⠟` (`U+281F`): every UMCC Unicode payload starts with a self-identifying **1-codepoint Braille metadata tag** (`U+2800..U+283F`) encoding the exact alphabet and safety profile, making decompression completely self-describing without out-of-band flags.

### Compression Telemetry & Mathematical Accounting

| Metric | Value | Breakdown / Accounting |
|---|---:|---|
| **Verification Status** | **Exact Match** | `CRC32C 0xD8299889` · Round-Trip Exact Verified |
| **Byte Reduction** | **-39.15%** | `3,257 B` → `1,982 B` |
| **Symbol Reduction** | **-75.68%** | `3,257 cps` → `792 cps` |
| **Ratio & Bit Density** | **1.64×** | `20.02 b/sym` · `3,123 UTF-8 B` · `1,541 UTF-16 units` |
| **Container Overhead** | **8 B** | Header `8 B` · Dictionary `0 B` · Integrity `0 B` |
| **Structural Elements** | **1 blk** | `0 rules` · `0 refs` · `12 evaluations` |
| **Execution & Memory** | **56.8 ms** | Est. peak working memory `64 KiB` |

Even on a payload dominated by uncompressible high-entropy pseudo-random keys and API tokens, UMCC preserves **100% byte-for-byte fidelity** while shrinking the binary representation by **39.15%** and compacting the textual representation by **75.68%** down to **792 symbols**.

---

## Architecture & Pipeline

```text
  Input (UTF-8 / Binary)
         │
         ▼
  ┌──────────────────────────────────────────┐
  │ 1. Information Analyzer                  │  Shannon H₀, Order-1 H₁, format classification
  └──────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────┐
  │ 2. Adaptive Content Segmentation         │  Entropy + Buzhash CDC chunk boundaries
  └──────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────┐
  │ 3. MDL Global Optimizer (12 Engines)     │  Evaluates candidate strategies + round-trip check
  └──────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────┐
  │ 4. UMCC1 Wire Container & Integrity      │  Magic 'UM', VarUint framing, CRC32C / SHA-256
  └──────────────────────────────────────────┘
         │
         ▼
  ┌──────────────────────────────────────────┐
  │ 5. Text / Unicode Representation Layer   │  Self-tagged U12..UMAX, Base91, Base85, Base64URL, Hex
  └──────────────────────────────────────────┘
```

---

## Compression Strategies (`0x00`–`0x0B`)

| ID | Strategy | Tier | Mathematical Core |
|---:|---|---|---|
| `0x00` | **Raw Passthrough (Fallback)** | `core` | Zero-expansion guarantee on incompressible streams |
| `0x01` | **Static Dictionary + rANS** | `core` | Frozen 272-entry config/JSON dictionary + Canonical Huffman / rANS |
| `0x02` | **LZ77 Sliding Window + rANS** | `core` | 64 KiB hash-chain match finder + Huffman tokens + split rANS distances |
| `0x03` | **BWT + MTF + RLE0 + Entropy** | `advanced` | $O(N \log N)$ prefix-doubling Burrows–Wheeler + Move-To-Front + bijective RLE0 |
| `0x04` | **Grammar Compression (Re-Pair SLG)** | `maximum` | Acyclic Straight-Line Grammar with recursive pair replacement + DAG depth validation |
| `0x05` | **Context Mixing + Range Coder** | `maximum` | 5-model bitwise Q8/Q12 integer probability mixer + 32-bit E1/E2/E3 arithmetic coder |
| `0x06` | **PPM Order-3/4 + Range Coder** | `advanced` | Order-3/4 Prediction by Partial Matching with deterministic escape + 32-bit range coder |
| `0x07` | **Structural JSON + Columnar** | `advanced` | Lossless CST / canonical token separation, prefix-factored key dict & typed columnar streams |
| `0x08` | **Numeric Delta + FoR + Rice** | `core` | Delimiter-preserving integer extraction, 1st/2nd-order Delta + ZigZag + Golomb–Rice |
| `0x09` | **High-Density Alphabet Packing** | `core` | Fixed-radix bijection for narrow alphabets (hex, digits, Base64/62, ASCII subsets) |
| `0x0A` | **Adaptive Reversible Pipeline** | `advanced` | Delta / XOR-Delta / 4-byte Shuffle transforms paired with deterministic rANS / Huffman |
| `0x0B` | **Combinatorial / Mixed-Radix** | `research` | Exact combinatorial number system $\binom{n}{k}$ ranking & mixed-radix packing |

---

## Unicode Representation Layers

UMCC encodes arbitrary binary containers into verified Unicode 15.1.0 scalar tables using exact `BigInt` radix packing (`512`-byte blocks with leading-zero preservation) and **zero surrogate codepoints**:

| Representation | Radix Size | Bits / Symbol | Supported Profiles |
|---|---:|---:|---|
| **`U12`** | $2^{12} = 4,096$ | `12.00` | Compatibility, Dense, Max Density, Experimental |
| **`U15`** | $2^{15} = 32,768$ | `15.00` | Compatibility, Dense, Max Density, Experimental |
| **`U16`** | $2^{16} = 65,536$ | `16.00` | Compatibility, Dense, Max Density, Experimental |
| **`U17`** | $2^{17} = 131,072$ | `17.00` | Dense, Max Density, Experimental |
| **`U18`** | $2^{18} = 262,144$ | `18.00` | Dense, Max Density, Experimental |
| **`U19`** | $2^{19} = 524,288$ | `19.00` | Max Density, Experimental |
| **`U20`** | $2^{20} = 1,048,576$ | `20.00` | Experimental |
| **`UMAX`** | Profile Maximum | `~16.16`–`20.11` | Compatibility (`72,990`), Dense (`263,349`), Max Density, Experimental |
| **ASCII / Binary** | `91 / 85 / 64 / 16` | `4.00`–`6.51` | `Base91`, `Base85`, `Base64URL`, `Hex`, Raw Binary |

### Unicode Profiles

- **`compatibility` (`72,990` scalars):** Verified `0` mutations under **NFC, NFD, NFKC, and NFKD** normalization.
- **`dense` (`263,349` scalars):** Assigned BMP/SMP/SIP + Private Use Area blocks; verified `0` NFC mutations.
- **`max_density`:** Extended scalar planes excluding non-characters and surrogates.
- **`experimental`:** Full non-surrogate Unicode scalar space (`0x0020..0x10FFFF` minus `0xD800..0xDFFF` and non-characters).

---

## Quick Start

### 1. Run the UMCC Interactive Web Laboratory

```bash
npm install
npm run dev
```

Open `http://localhost:3000` to access all seven laboratory workspaces:
**`Codec`** · **`Algorithm Lab`** · **`Benchmark`** · **`Test Suite`** · **`Unicode Lab`** · **`Specification`** · **`Settings`**

Or open **`UMCC-STANDALONE.html`** directly in any modern browser—completely offline with zero build step.

### 2. Run Automated Tests & Type Checks

```bash
# Run deterministic unit, integration, property, 250-trial fuzz, Unicode & vector tests
npx --yes tsx --test src/umcc/umcc.test.ts

# TypeScript check & production build
npm run lint
npm run build
```

### 3. Use the Zero-Dependency JavaScript Reference Bundle

Import `UMCC-REFERENCE.js` in Node.js (ESM) or any modern browser:

```js
import {
  compress,
  decompress,
  compressToUnicode,
  decompressFromUnicode,
  inspect,
  validate,
} from './UMCC-REFERENCE.js';

const input = JSON.stringify({ service: 'auth-gateway', enabled: true, port: 3000 });

// Compress to self-identifying high-density Unicode text
const encoded = compressToUnicode(input, {
  level: 'extreme',
  mode: 'exact',
  representation: 'unicode_u20',
  unicodeProfile: 'experimental',
  integrity: 'standard',
});

// Inspect header & strategy metadata without trusting unverified output
const meta = inspect(encoded);
console.log(meta); // { valid: true, version: 1, representation: 'unicode_u20', ... }

// Decompress with strict byte-for-byte & CRC32C/SHA-256 verification
const restored = decompressFromUnicode(encoded);
console.assert(restored.text === input && restored.integrityVerified);
```

---

## Empirical Benchmarks

Measured directly against the UMCC v1.0.0 reference core and Node `zlib` (`gzip` / `deflateRaw`). Full methodology and dataset details are available in [`UMCC-BENCHMARKS.md`](./UMCC-BENCHMARKS.md).

| Dataset | Orig (B) | UMCC Balanced (B) | UMCC Extreme (B) | UMCC Extreme U16 (cps) | UMCC Extreme U20 (cps) | Gzip (B) | Deflate-Raw (B) | Selected Strategy |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| Simple JSON (24 flags) | 533 | 129 | **102** | 53 | 42 | 120 | 102 | PPM Order-3 + Range Coder |
| Repeated Schema Array (40 rows) | 6,361 | 591 | **573** | 289 | 232 | 604 | 586 | PPM Order-3 + Range Coder |
| Complex Config JSON (24 props) | 3,939 | 850 | 767 | 386 | 309 | 643 | 625 | PPM Order-3 + Range Coder |
| Sequential Numbers (120 ints) | 718 | **178** | **178** | 91 | 73 | 213 | 195 | BWT + MTF + RLE0 + Entropy |
| Base62 Identifiers (40 lines) | 1,079 | 915 | 862 | 433 | 347 | 851 | 833 | Context Mixing + Range Coder |
| Incompressible Random (512 B) | 512 | **524** | **524** | 264 | 212 | 535 | 517 | Raw Passthrough (Fallback) |

---

## Specification & Documentation

| File | Purpose |
|---|---|
| [`UMCC-SPECIFICATION-v1.md`](./UMCC-SPECIFICATION-v1.md) | Normative mathematical & protocol specification |
| [`UMCC-BINARY-FORMAT.md`](./UMCC-BINARY-FORMAT.md) | Bit-exact `UMCC1` wire container layout (`0x55 0x4D`), VarUint, segments & trailers |
| [`UMCC-MATHEMATICS.md`](./UMCC-MATHEMATICS.md) | Entropy bounds, MDL scoring, Q8/Q12 integer context mixing, rANS & combinatorial ranking |
| [`UMCC-PSEUDOCODE.md`](./UMCC-PSEUDOCODE.md) | Language-independent pseudocode for Rust, C++, Go, Python, and Zig ports |
| [`UMCC-INTEGRATION-GUIDE.md`](./UMCC-INTEGRATION-GUIDE.md) | API contract, security decoder limits, and embedding patterns |
| [`UMCC-COMPATIBILITY.md`](./UMCC-COMPATIBILITY.md) | Versioning rules, compliance profiles, and Unicode 15.1.0 normalization guarantees |
| [`UMCC-TEST-VECTORS.json`](./UMCC-TEST-VECTORS.json) | 8 official deterministic cross-language verification vectors |
| [`UMCC-BENCHMARKS.md`](./UMCC-BENCHMARKS.md) | Empirical comparison against native codecs and raw representations |
| [`UMCC-REFERENCE.js`](./UMCC-REFERENCE.js) | Single-file zero-dependency ESM reference codec bundle |
| [`UMCC-STANDALONE.html`](./UMCC-STANDALONE.html) | Self-contained single-file offline HTML UMCC Laboratory |

---

## Security & Non-Encryption Notice

> **Compression is not encryption.**  
> UMCC encodings preserve information reversibly and do not protect passwords, API keys, tokens, or confidential payloads against inspection. The decoder enforces strict memory, recursion depth, segment count, and output-size bounds (`DEFAULT_DECODER_LIMITS`) alongside RFC 3720 CRC32C and SHA-256 verification to defend against malformed payloads and decompression bombs.
