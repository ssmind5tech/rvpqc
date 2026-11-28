# rvpqc results

Instructions retired per operation, measured exactly with QEMU `-icount` (64-bit `instret`, measurement overhead calibrated and subtracted).

## Environment

| Item | Value |
|---|---|
| date (UTC) | 2026-11-28 19:12 |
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
| ML-KEM-512 | keypair | 994,260 | 994,160 | 994,313 | 6,024 | 22,596 | PASS |
| ML-KEM-512 | encaps | 1,065,575 | 1,065,479 | 1,065,632 | 8,664 | 22,596 | PASS |
| ML-KEM-512 | decaps | 1,232,197 | 1,232,101 | 1,232,254 | 9,416 | 22,596 | PASS |
| ML-KEM-768 | keypair | 1,610,319 | 1,609,993 | 1,610,367 | 10,152 | 22,852 | PASS |
| ML-KEM-768 | encaps | 1,758,631 | 1,758,305 | 1,758,632 | 13,288 | 22,852 | PASS |
| ML-KEM-768 | decaps | 1,979,265 | 1,978,939 | 1,979,266 | 14,376 | 22,852 | PASS |
| ML-KEM-1024 | keypair | 2,529,236 | 2,528,646 | 2,555,015 | 15,288 | 23,500 | PASS |
| ML-KEM-1024 | encaps | 2,707,559 | 2,706,922 | 2,733,338 | 18,904 | 23,500 | PASS |
| ML-KEM-1024 | decaps | 2,988,879 | 2,988,242 | 3,014,658 | 20,472 | 23,500 | PASS |
| ML-DSA-44 | keypair | 3,513,453 | 3,461,174 | 3,565,604 | 38,184 | 30,096 | PASS |
| ML-DSA-44 | sign | 7,054,547 | 5,088,829 | 8,479,810 | 51,640 | 30,096 | PASS |
| ML-DSA-44 | verify | 3,620,721 | 3,620,699 | 3,620,823 | 35,880 | 30,096 | PASS |
| ML-DSA-65 | keypair | 6,188,437 | 6,188,190 | 6,188,737 | 60,712 | 29,708 | PASS |
| ML-DSA-65 | sign | 17,778,074 | 8,067,205 | 34,581,526 | 79,288 | 29,708 | PASS |
| ML-DSA-65 | verify | 6,124,361 | 6,124,284 | 6,124,443 | 57,432 | 29,708 | PASS |
| ML-DSA-87 | keypair | 10,536,609 | 10,484,539 | 10,588,853 | 97,560 | 29,848 | PASS |
| ML-DSA-87 | sign | 13,199,756 | 13,199,632 | 27,634,145 | 122,280 | 29,848 | PASS |
| ML-DSA-87 | verify | 10,533,625 | 10,533,367 | 10,533,903 | 92,520 | 29,848 | PASS |
| SLH-DSA-SHA2-128f | keypair | 23,177,510 | 23,177,510 | 23,177,510 | 3,804 | 52,347 | PASS |
| SLH-DSA-SHA2-128f | sign | 542,333,208 | 542,297,110 | 542,369,306 | 4,620 | 52,347 | PASS |
| SLH-DSA-SHA2-128f | verify | 32,652,428 | 32,202,319 | 33,102,537 | 3,964 | 52,347 | PASS |
| SLH-DSA-SHAKE-128f | keypair | 106,362,236 | 106,362,236 | 106,362,236 | 3,520 | 52,347 | PASS |
| SLH-DSA-SHAKE-128f | sign | 2,487,524,381 | 2,486,646,739 | 2,488,402,024 | 4,336 | 52,347 | PASS |
| SLH-DSA-SHAKE-128f | verify | 150,876,407 | 150,700,795 | 151,052,020 | 3,664 | 52,347 | PASS |

Instruction counts are not cycle counts: real time depends on the core's pipeline and memory system. Code size covers the algorithm and its hash code, excluding the benchmark harness. For SLH-DSA it covers the whole slhdsa-c library (all 12 parameter sets and both hash families), so it is the same for every SLH-DSA variant.
