# Changelog

## Unreleased

### Fixed
- **`S_identity` formula scaling bug** (`docs/mathematics/formal-model.md`
  §3.2). The original formula `100·(1-d)/2·confidence` has a maximum
  value of `50·confidence` at `d=0` (a *perfect* device/behavior match) —
  meaning a fully-recognized returning device scored no differently from
  an unknown first-time device using the "neutral prior" default. This
  made trust score effectively unable to improve from device recognition
  alone. Corrected to `100·(1-d/2)·confidence`, which ranges the full
  `[0, 100·confidence]` and treats `d=1` (orthogonal / no information) as
  the neutral midpoint. The "no baseline yet" case is now explicitly
  defined as `d=1` (§3.2.1) rather than an ad hoc separate constant.
  Discovered via `reference/storage/` persistence testing: trust score
  was not increasing across repeated legitimate sessions for the same
  subject as expected. See `tests/unit/test_trust_engine.py`.

### Added
- `reference/storage/sqlite_store.py` — SQLite-backed persistence for
  subject baselines and trust history, so state survives process
  restarts (Phase 1 was in-memory only).
- `PersistentSubjectRegistry` / `PersistentTrustHistory` — drop-in
  persistent variants of the in-memory reference classes.
- `identitydna reset` CLI command to wipe persisted demo state.
- Gateway bootstrap rule: a subject's first-ever Identity Vector is now
  enrolled as their baseline regardless of that session's trust decision
  (previously, enrollment on `DENY` was skipped entirely, which made a
  low-scoring first session an unrecoverable dead end — no baseline
  could ever form, so distance stayed `None`/neutral forever).
- **History deadlock** (`formal-model.md` §3.3.1). With the strict
  original reading of "accepted without step-up", `STEP_UP` counted as a
  history *failure*, but `ALLOW` requires decent `S_history` — so a
  subject could never accumulate the history needed to ever reach
  `ALLOW`, a permanent-lockout deadlock discovered by running the demo
  handshake repeatedly against the new SQLite persistence layer.
  Redefined `match(t-k)=1` for `decision ∈ {ALLOW, STEP_UP}` (only an
  outright `DENY` counts as failure), and first-ever (no-baseline)
  sessions are no longer recorded into history at all. Verified end to
  end: repeated logins from the same device now progress
  `DENY → STEP_UP → STEP_UP (higher score, plateaus)` instead of being
  stuck at `DENY` forever. See
  `tests/unit/test_handshake_integration.py::test_trust_score_improves_across_repeated_sessions_same_device`.

## Phase 1.2 — Property-based / fuzz testing

### Added
- `tests/property/` — Hypothesis-driven property-based tests across
  crypto (14 tests), identity-engine (5), trust-engine (10), session-engine
  (7), and adversarial handshake state-machine tests (9): 45 property
  tests, each running 100-300+ randomized examples per run (thousands of
  cases total per full suite run), on top of the 30 example-based unit
  tests. Full suite: 75 tests.

### Fixed
- **Remote DoS via malformed `ENTROPY.behavioral_sample`**
  (`entropy-engine/normalizer.py::normalize_behavior`). A client sending
  `typing_cadence_ms` as a non-list value (e.g. a string) caused an
  unhandled `TypeError` inside `sum()`/iteration, which would crash the
  request handler on the server side — an unauthenticated remote DoS
  vector, since ENTROPY is processed before any signature is verified.
  Found by `tests/property/test_identity_properties.py`'s fuzz strategy
  (which deliberately includes wrong-typed values for every field).
  Fixed to validate/coerce defensively and degrade to the neutral case
  instead of raising, per threat-model.md §2 ("the client device is
  fully untrusted"). Same defensive fix applied to
  `normalize_context`'s `tz_offset_min` parsing (same bug class, found
  by inspection after the first fix).
- `TrustHistory.score()` floating-point drift slightly outside `[0,100]`
  (e.g. `100.00000000000001`) under certain EWMA summation orders — now
  defensively clamped. Found by
  `tests/property/test_trust_properties.py::test_history_all_true_gives_max_score`.

Install: `pip install hypothesis` (added to `reference/requirements.txt`).
Run: `python3 -m pytest tests/property -v`

## Phase 1.3 — TypeScript/JavaScript SDK + cross-language interop

### Added
- `sdk/javascript/` — a real, working TypeScript client SDK (`@noble/curves`,
  `@noble/hashes`), mirroring the Python reference module-for-module:
  crypto primitives, entropy normalizer, Identity Vector compiler,
  client-side handshake builder (`ClientSession`). 17 passing unit tests
  (`npm test`, Node's built-in test runner).
- `tests/interop/test_ts_python_parity.py` — automated regression test
  asserting byte-identical cryptographic output between the TS and
  Python implementations for the same input (hashes, HKDF, normalization
  digests, full Identity Vector). Prevents silent cross-language drift.
- `sdk/javascript/src/demo/demoHttpClient.ts` — a TypeScript client that
  completes a real handshake against the Python FastAPI reference
  server over HTTP, including a genuine Ed25519 signature generated in
  TypeScript and verified server-side in Python. Confirmed the same
  DENY → STEP_UP trust-score progression as the Python CLI demo (shared
  SQLite persistence).

### Fixed (found via the interop parity check, before ever shipping)
- `hkdfExpandVector` initially used full extract-then-expand HKDF
  (`@noble/hashes`'s `hkdf()`), silently producing a *different but
  still valid-looking* Identity Vector than Python's HKDF-**Expand**-only
  construction (`cryptography`'s `HKDFExpand`). Fixed to use
  `@noble/hashes/hkdf.js`'s `expand()` directly. This class of bug is
  exactly what byte-for-byte interop testing is for — the output would
  have looked completely plausible (valid unit vector, valid digest) in
  isolation, and only comparison against the reference implementation
  revealed the mismatch.
- The `iv_digest` hash input must be one flat concatenated byte blob
  (matching Python's `b"".join(...)`), not 256 individually
  length-prefixed parts (the normal multi-part domain-separation
  pattern used everywhere else). Same fix category: silent, plausible,
  wrong.

See `sdk/javascript/README.md` for the full writeup and how to run the
cross-language demo yourself.

## Phase 3 — Rust SDK + three-way cross-language interop

### Added
- `sdk/rust/` — a real, working Rust client SDK (`ed25519-dalek`,
  `x25519-dalek`, `blake3`, `hkdf`), mirroring the Python reference and
  TypeScript SDK module-for-module: crypto primitives, entropy
  normalizer, Identity Vector compiler, client-side handshake builder
  (`ClientSession`). 17 passing tests (`cargo test`).
- `tests/interop/test_cross_language_parity.py` — extended from a
  two-way (Python/TypeScript) to a **three-way** interop check:
  Python↔TypeScript, Python↔Rust, and TypeScript↔Rust are each
  asserted to produce byte-identical cryptographic digests for the same
  input. All three pairs pass.
- `sdk/rust/src/bin/demo_http_client.rs` — a Rust client that completes
  a real handshake against the Python FastAPI reference server over
  HTTP, including a genuine Ed25519 signature generated in Rust and
  verified server-side in Python. Confirmed the same DENY → STEP_UP
  trust-score progression as the Python and TypeScript demos (shared
  SQLite persistence).

### Notable: no new digest-parity defects found this time
Unlike the TypeScript port (two real defects found via interop
testing, see Phase 1.3 above), the Rust implementation matched the
Python reference's `iv_digest` exactly on its first successful build
and run. This is attributed to deliberately applying the two lessons
from the TypeScript defects *before* writing the Rust code (HKDF-Expand-
only via `Hkdf::from_prk`, and a single concatenated byte blob for the
`iv_digest` input) rather than discovering them independently a second
time. Documented in `sdk/rust/README.md`'s Interoperability section as
a concrete illustration of why cross-language defect writeups (not just
"it's fixed now") have reuse value for a third implementation.

### Toolchain note
This environment's available Rust toolchain (Ubuntu 24.04's `apt`
package, rustc 1.75.0) predates the Rust 2024 edition (stabilized in
1.85) that several current crate majors now require. `sdk/rust/Cargo.toml`
pins affected dependencies to older, still-current-API-compatible
versions (`ed25519-dalek 1.0.1`, `x25519-dalek 1.1.1`, `blake3 1.3.3`,
`base64 0.13`, `ureq` instead of `reqwest`). See `sdk/rust/README.md`
for details if bumping these on a newer toolchain.
