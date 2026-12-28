# rttp

**RTTP (Resonant Time Transfer Protocol) for Rust: `rttp://` intent addressing,
`ROUTE_SHARD` derivation, the `PulseHeader128` codec, and the published
conformance vectors that prove an implementation is right.**

[AICENT-002 sec. 4.1](https://rttp.com/URI/) - [sec. 10](https://rttp.com/URI/) - spec v1.2.6 - zero dependencies (default build) - `#![forbid(unsafe_code)]`

---

## Verify it -- no trust required

```console
$ cargo test
...
test result: ok. 13 passed; 0 failed; 0 ignored    # unit tests
test result: ok. 1 passed; 0 failed; 0 ignored     # doc tests
```

That is the point of this crate. A specification is worth exactly what an
independent implementation can reproduce from it -- so instead of asking you to
believe a table of numbers, this ships the vectors and replays them locally:
the conformance replay walks **6 positive URIs + 15 fail-closed rejections +
3 frame vectors + 1 compat vector + 9 fail-closed frames + 1 accepted frame +
1 envelope vector** -- the full published set, byte for byte, with the
Ed25519 envelope sub-check active when the optional feature is on.
All offline, no account, no network.

The three implementations -- Python (`pip install rttp`), JavaScript
(`npm install @aicent/rttp`), and this one -- **share no code** and agree byte
for byte on the same 35-vector published corpus
(`sha256 8640e390...`, shipped in all three packages; the Rust conformance replay adds one separate Ed25519 envelope sub-check when the optional feature is active).

---

## Install

```console
cargo add rttp
```

Zero dependencies in the default build: SHA-256 is implemented in-crate
(known-answer tested against NIST vectors) and the vector file is read through
a minimal in-crate JSON reader. The sovereign seal envelope is available
behind the optional `ed25519` feature -- the same split as the Python package's
`[ed25519]` extra.

---

## Quickstart

```rust
use rttp::rttp_uri;

let parsed = rttp_uri::parse("rttp://brain.epoekie.aicent/verify").unwrap();

parsed.authority;              // 'brain.epoekie.aicent'
parsed.action;                 // 'verify'
parsed.route_shard_hex();      // '459e543b73d86005b72ba77d5756e83c' -- pure computation
```

The same value the Python and JavaScript implementations derive, from code
that shares nothing with either.

Addressing is **DNS-free** (AICENT-002 sec. 10.5): the routing shard derives from the
authority by SHA-256, so no registry, resolver or network is involved.
Malformed input is rejected rather than normalised -- a case variant is not a
spelling difference, it is a different string. No fallback, no `rttps`.

### Frame -- `PulseHeader128`

```rust
use rttp::build_for_uri;

let raw = build_for_uri(1, 255, 1, "rttp://brain.epoekie.aicent/verify",
                        &aid_origin, timestamp_ns)?;
assert_eq!(raw.len(), 128);
```

Bytes `0x00`-`0x65` are untouched and `VERSION_ID` stays 130 -- the v1.2.6
extension block (`0x66`-`0x7F`: SPEC_REV, FLAGS, ACTION) only fills bytes that
were already zero, so readers of the old layout keep working.

### Seal -- sovereign envelope (feature `ed25519`)

```toml
rttp = { version = "1.4.0", features = ["ed25519"] }
```

Ed25519, self-certifying (`AID = SHA-256(public key)`), canonical signing
input prefixed `rttp-seal-v1\n`, `ts`/`nonce` inside the signature, 120-second
freshness. The verifier needs only the envelope -- no key directory, no issuer.

---

## Scope -- what this crate is not

| | |
|:---|:---|
| OK **Addressing / ROUTE_SHARD** | Real, and specified (AICENT-002 sec. 10.2 / sec. 10.3 / sec. 10.5). |
| OK **Framing** | Real, and specified (AICENT-002 sec. 4.1 + SPEC/RTTP-FRAME-EXT-v1.2.6). |
| OK **Sealing** | Real, and specified (draft) -- feature `ed25519`. |
| OK **Conformance vectors + independent replay** | Published and generated. |
| NO **Transport** | **Not here.** No sockets, no `send()` -- the codec stays dependency-free and auditable. |
| NO **Routing service** | `ROUTE_SHARD` is computed locally; delivering a frame to that hash is an operator's job. |
| NO **Confidentiality** | Signing is not encryption. |

Unknown revisions, algorithms and malformed input **fail closed** everywhere.
Nothing in this crate is ever accepted because a check could not be performed.

---

## Naming

| Ecosystem | Name | Status |
|:---|:---|:---|
| crates.io | `rttp` | **this crate** -- `1.4.0`; the first formal (non-pre-release) publication was `1.3.1`; the earlier `1.2.8-alpha` remains published and is not yanked |
| PyPI | `rttp` | **published** -- the Python reference implementation; `pip install rttp` |
| npm | **`@aicent/rttp`** | **published** -- the JavaScript independent implementation |

---

## Specification status

* **`rttp` URI scheme** -- **submitted / Provisional / under review**: IANA "URI Schemes" registry,
  Provisional, **CRI 27** (2026-09-22), submitted under RFC 7595.
* **Internet-Draft (IETF)** -- under IETF review as the combined Individual
  Submission Internet-Draft `draft-li-rttp-iqa-addressing` (revision -04,
  54 pp., 2026-12-20, informational -- both schemes, one document):
  https://datatracker.ietf.org/doc/draft-li-rttp-iqa-addressing/ .
  TXT sha256 `c2df169d67bf7a0688c5fbd1a2fac852511639f33d2e52b3863536792d678992`.
  An Internet-Draft is a working document -- it is not an IETF standard and
  carries no IETF endorsement.
* **Conformance records** -- sealed runs and vector families:
  https://iqa.org/conformance/ ; the published vector sets are pinned at
  https://iqa.org/challenge/ .

  **Corpus distinction.** The 35-vector challenge is the frozen v1.3.x package corpus; draft-04 semantic conformance (sealed records §6.5, scoped seal keys §8.2.1, Organ Authorization credential §8.2.2, refusal reasons §8.1/§11.3) is recorded at https://iqa.org/conformance/ .
* **Frame layout** -- AICENT-002 sec. 4.1, extended by `SPEC/RTTP-FRAME-EXT-v1.2.6.md`.
* **Seal envelope** -- `SPEC/RTTP-SEAL-ENVELOPE-v1.2.6.md`, a **draft**.
* **AE-128** -- the answer-side counterpart of the pulse frame lives in the
  sibling crate `iqa-org` 1.4.0 (`iqa_org::envelope`); the two carriers do not
  parse each other and MUST NOT be conflated.

Where this crate and a specification disagree, **the specification wins and
the crate is wrong.** Please report it.

---

## License

Apache-2.0. See `LICENSE`.
