# INVARIANT ZKAEDI
### High-Assurance Systems Architecture, Deterministic Compilers & Verification Infrastructure

![Verification Gates](https://img.shields.io/badge/Verification%20Gates-GATE%201--5%20PASSING-brightgreen?style=for-the-badge&logo=checkmarx)
![Trust Model](https://img.shields.io/badge/Trust%20Model-MACHINE%20ENFORCED-blue?style=for-the-badge&logo=shield)
![License](https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-green?style=for-the-badge)

---

## System Verification Control Plane

```text
INVARIANT ZKAEDI CONTROL PLANE (github.com/invariantzkaedi)
========================================================================================
REPOSITORY           VERIFIED INVARIANT                           EVIDENCE TARGET  STATUS
========================================================================================
ZCC                  Stage-2/Stage-3 Byte-Identical Fixed Point   [evidence/1]     PASS (0)
ZCC                  Rust Frontend Smoke (6/6 Test Gates)         [evidence/2]     PASS (0)
ZKAEDI-Protocol      State Transition Guard (CWE-284 Rejection)   [evidence/3]     PASS (0)
ZKAEDI-Protocol      Memory Buffer Zeroization (ctypes.memset)   [evidence/4]     PASS (0)
ZKAEDI-AI            EVM Invariant Suite (--prove-no-revert)       [evidence/5]     PASS (0)
ZKAEDI-Prime         Gauntlet (50k Steps Subcritical Regime)      [evidence/6]     PASS (0)
========================================================================================
[evidence/1]: https://github.com/invariantzkaedi/ZCC/blob/main/BOOTSTRAP_BASELINES.tsv
[evidence/2]: https://github.com/invariantzkaedi/ZCC/blob/main/tickets/b299f43-gate-evidence.md
[evidence/3]: https://github.com/invariantzkaedi/ZKAEDI-Protocol/blob/main/docs/evidence/ledger_guard.log
[evidence/4]: https://github.com/invariantzkaedi/ZKAEDI-Protocol/blob/main/docs/evidence/zeroization.log
[evidence/5]: https://github.com/invariantzkaedi/ZKAEDI-AI/blob/main/artifacts/proofs/evm_receipt.json
[evidence/6]: https://github.com/invariantzkaedi/ZKAEDI-Prime/blob/main/evidence/gauntlet/latest/result.json
```

---

## Ecosystem Architecture

```mermaid
graph TD
    A[ZCC Self-Hosting Compiler] --> B[Shared SSA Intermediate Representation]
    B --> C[X86-64 Native Codegen Engine]
    B --> D[Web3 EVM Lifter]
    A --> E[ZKAEDI Zero-Trust Microservice]
    E --> F[Multi-Model AI Security Harness]
```

---

## High-Assurance Repository Verification Matrix

All artifact paths resolve directly to tracked, non-empty evidence targets:

| Repository | Component | Verification Interface | Verified Invariant | Tracked Execution Artifact | Gate Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **ZCC** | Self-Hosting C99 Compiler | `make verify` | Stage 2/3 assembly byte-identity (exit 0) | [BOOTSTRAP_BASELINES.tsv](https://github.com/invariantzkaedi/ZCC/blob/main/BOOTSTRAP_BASELINES.tsv) | Gate 1 Pass |
| **ZCC** | Rust Frontend Subsystem | `make rust-front-smoke` | 6/6 integration tests pass (exit 0) | [tickets/b299f43-gate-evidence.md](https://github.com/invariantzkaedi/ZCC/blob/main/tickets/b299f43-gate-evidence.md) | Smoke Pass |
| **ZKAEDI-Protocol** | Zero-Trust Auth Ledger | `make verify` | SQLite trigger rejects unauthorized transitions | [ledger_guard.log](https://github.com/invariantzkaedi/ZKAEDI-Protocol/blob/main/docs/evidence/ledger_guard.log) | Gate 4 Pass |
| **ZKAEDI-Protocol** | Credential Memory Scrub | `pytest tests/test_zeroization.py` | ctypes.memset overwrites key buffer with 0x00 | [zeroization.log](https://github.com/invariantzkaedi/ZKAEDI-Protocol/blob/main/docs/evidence/zeroization.log) | Security Pass |
| **ZKAEDI-AI** | Symbolic EVM Harness | `make verify` | Proves --prove-no-revert invariant | [evm_receipt.json](https://github.com/invariantzkaedi/ZKAEDI-AI/blob/main/artifacts/proofs/evm_receipt.json) | SMT Pass |
| **ZKAEDI-Prime** | Hamiltonian Field Solver | `make verify-gauntlet` | 50,000 steps subcritical (eta=0.4) zero scar drift | [result.json](https://github.com/invariantzkaedi/ZKAEDI-Prime/blob/main/evidence/gauntlet/latest/result.json) | Gauntlet Pass |

---

## Rigorous Proof Taxonomy & Security Boundaries

Every system assertion is factored into four distinct levels:

### 1. ZCC Compiler Subsystem
* **Observed Result**: `cmp zcc2.s zcc3.s` terminates with exit code 0.
* **Verified Property**: Stage-2 and Stage-3 emitted assembly artifacts are 100% byte-identical under the tested Linux/POSIX environment.
* **Security Implication**: Demonstrates deterministic fixed-point convergence for the exercised C99 compilation pass.
* **Explicit Non-Guarantee**: *Does NOT establish the absence of all compiler/toolchain backdoors, or formal correctness over unexercised language constructs.*

### 2. ZKAEDI Credential Memory Zeroization
* **Observed Result**: Memory addresses of active `bytearray` credential buffers contain 0x00 bytes immediately following `ctypes.memset` invocation.
* **Verified Property**: Specific mutable key buffer memory addresses are scrubbed to zero prior to Python garbage collection.
* **Security Implication**: Reduces the temporal window of exposure for plain-text Ed25519 secret keys in active process heap memory.
* **Explicit Non-Guarantee**: *Does NOT establish complete immunity to OS kernel core dump scraping, swap-to-disk leaks, or hardware side-channel attacks unless OS page pinning (mlock) is active.*

---

## Standard Repository Layout

Every repository in the portfolio follows this machine-verifiable directory contract:

```text
repository/
├── .github/
│   └── workflows/
│       ├── verification.yml         # CI workflow powering dynamic status badges
│       └── release-evidence.yml      # Publishes hash-addressed evidence bundle
├── docs/
│   ├── SECURITY_MODEL.md            # Threat scope & non-guarantees
│   ├── REPRODUCIBILITY.md           # Toolchain versions & CLI flags
│   └── adr/                         # Architectural Decision Records
├── evidence/
│   ├── manifest.json                # Machine-readable evidence index
│   ├── provenance.jsonl             # Execution lineage audit log
│   ├── sha256sums.txt               # SHA-256 checksums of binaries/artifacts
│   ├── latest/
│   │   ├── cmp_selfhost.log         # Captured raw stdout/stderr from cmp
│   │   └── rust_smoke.log           # Captured raw stdout/stderr from make rust-front-smoke
│   └── gauntlet/latest/result.json  # Run-specific execution evidence artifact
├── scripts/
│   ├── generate_evidence_manifest.py # Parameterized log & exit code capturer
│   ├── verify.py                    # Pre-push and local verification CLI
│   └── verify_evidence.py           # Evidence manifest & exit_code == 0 validator
├── tests/
│   └── test_verifier_fault_injection.py # Hermetically isolated end-to-end verifier test
├── Makefile                         # Canonical native Linux interface with pipefail
├── SECURITY.md                      # Vulnerability reporting & policy
└── README.md                        # First-screen hierarchy standard
```

---

INVARIANT ZKAEDI ARCHITECTURE GROUP  
Engineered for Determinism, Zero-Trust Verification & Compounding System Integrity.
