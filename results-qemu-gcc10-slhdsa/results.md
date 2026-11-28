# rvpqc results

Instructions retired per operation, measured exactly with QEMU `-icount` (64-bit `instret`, measurement overhead calibrated and subtracted).

## Environment

| Item | Value |
|---|---|
| date (UTC) | 2026-11-28 19:05 |
| RISC-V compiler | riscv64-unknown-elf-gcc () 10.2.0 |
| QEMU | QEMU emulator version 6.2.0 (Debian 1:6.2+dfsg-2ubuntu6.31) |
| host compiler (differential check) | cc (Ubuntu 11.4.0-1ubuntu1~22.04.3) 11.4.0 |
| host | Linux x86_64 |
| PQClean commit | 0586a82 |
| slhdsa-c commit | 174c02e |
| configurations | rv32im -O2 |
| extra compiler flags | none |
| runs per operation | ML-KEM/ML-DSA 5, SLH-DSA 2 |

## Results: rv32im -O2

| Algorithm | Operation | Instructions (median) | Min | Max | Peak stack (B) | Code (B) | Check |
|---|---|---:|---:|---:|---:|---:|---|
| SLH-DSA-SHA2-128f | keypair | 23,177,510 | 23,177,510 | 23,177,510 | 3,804 | 52,347 | PASS |
| SLH-DSA-SHA2-128f | sign | 542,333,208 | 542,297,110 | 542,369,306 | 4,620 | 52,347 | PASS |
| SLH-DSA-SHA2-128f | verify | 32,652,428 | 32,202,319 | 33,102,537 | 3,964 | 52,347 | PASS |
| SLH-DSA-SHAKE-128f | keypair | 106,362,236 | 106,362,236 | 106,362,236 | 3,520 | 52,347 | PASS |
| SLH-DSA-SHAKE-128f | sign | 2,487,524,381 | 2,486,646,739 | 2,488,402,024 | 4,336 | 52,347 | PASS |
| SLH-DSA-SHAKE-128f | verify | 150,876,407 | 150,700,795 | 151,052,020 | 3,664 | 52,347 | PASS |

Instruction counts are not cycle counts: real time depends on the core's pipeline and memory system. Code size covers the algorithm and its hash code, excluding the benchmark harness. For SLH-DSA it covers the whole slhdsa-c library (all 12 parameter sets and both hash families), so it is the same for every SLH-DSA variant.
