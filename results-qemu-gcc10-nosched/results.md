# rvpqc results

Instructions retired per operation, measured exactly with QEMU `-icount` (64-bit `instret`, measurement overhead calibrated and subtracted).

## Environment

| Item | Value |
|---|---|
| date (UTC) | 2026-11-28 18:55 |
| RISC-V compiler | riscv64-unknown-elf-gcc () 10.2.0 |
| QEMU | QEMU emulator version 6.2.0 (Debian 1:6.2+dfsg-2ubuntu6.31) |
| host compiler (differential check) | cc (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0 |
| host | Linux x86_64 |
| PQClean commit | 0586a82 |
| slhdsa-c commit | 4745143 |
| configurations | rv32im -O2 |
| extra compiler flags | -fno-schedule-insns |
| runs per operation | ML-KEM/ML-DSA 5, SLH-DSA 2 |

## Results: rv32im -O2

| Algorithm | Operation | Instructions (median) | Min | Max | Peak stack (B) | Code (B) | Check |
|---|---|---:|---:|---:|---:|---:|---|
| ML-KEM-768 | keypair | 1,149,046 | 1,148,700 | 1,149,096 | 10,052 | 19,572 | PASS |
| ML-KEM-768 | encaps | 1,296,646 | 1,296,300 | 1,296,648 | 13,188 | 19,572 | PASS |
| ML-KEM-768 | decaps | 1,517,207 | 1,516,861 | 1,517,209 | 14,276 | 19,572 | PASS |
| ML-DSA-44 | keypair | 2,440,374 | 2,408,758 | 2,471,936 | 38,072 | 26,824 | PASS |
| ML-DSA-44 | sign | 5,628,252 | 3,951,435 | 6,764,616 | 51,528 | 26,824 | PASS |
| ML-DSA-44 | verify | 2,597,907 | 2,597,885 | 2,598,013 | 35,768 | 26,824 | PASS |

Instruction counts are not cycle counts: real time depends on the core's pipeline and memory system. Code size covers the algorithm and its hash code, excluding the benchmark harness. For SLH-DSA it covers the whole slhdsa-c library (all 12 parameter sets and both hash families), so it is the same for every SLH-DSA variant.
