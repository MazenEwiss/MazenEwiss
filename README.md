# Mazen Hatem

Fourth-year Computer Engineering student at Cairo University (B.Eng., Class of 2027, GPA 3.87/4.00).  
Working across compilers, SIMD assembly, C++ proxies, backend microservices, and mobile/hardware systems.

[LinkedIn](https://www.linkedin.com/in/mazen-hassan122/) · [VideoLAN GitLab](https://code.videolan.org/Mazen_Hassan) · [GSoC 2026 Report](https://gist.github.com/MazenEwiss/65b3f262d7fa8663079ec8b84bcc53ed) · [Email](mailto:mazenrory@gmail.com)

---

## Open Source

### VideoLAN (VLC) - Google Summer of Code 2026
Built `checkasm`-based SIMD assembly testing infrastructure for VLC across x86, ARM/AArch64, PowerPC, and RISC-V ([Final Report](https://gist.github.com/MazenEwiss/65b3f262d7fa8663079ec8b84bcc53ed)):
- **Merged** [!9822](https://code.videolan.org/videolan/vlc/-/merge_requests/9822): Added `vlc_CPU_set()` runtime CPU capability override and removed compile-time constant folding in `vlc_CPU_XXX()` macros to isolate SIMD tiers without modifying `Probe()` call sites.
- **Merged** [!9389](https://code.videolan.org/videolan/vlc/-/merge_requests/9389): Integrated `videolan/checkasm` into VLC.
- **Merged** [!9497](https://code.videolan.org/videolan/vlc/-/merge_requests/9497), [!9546](https://code.videolan.org/videolan/vlc/-/merge_requests/9546), [!9888](https://code.videolan.org/videolan/vlc/-/merge_requests/9888): Split deinterlace merge routines into modular `isa/x86` (SSE2), `isa/ppc` (AltiVec), and C fallback submodules; removed legacy `EndMerge`/`EndSSE` hooks.
- **In review** [!9337](https://code.videolan.org/videolan/vlc/-/merge_requests/9337), [!9624](https://code.videolan.org/videolan/vlc/-/merge_requests/9624), [!9406](https://code.videolan.org/videolan/vlc/-/merge_requests/9406): `vlc-checkasm` Meson/Autotools harness, `merge8`/`merge16` SIMD tests, and Yadif `isa/x86` migration.

### LLVM (`llvm/llvm-project`)
- **Merged** [#230840](https://github.com/llvm/llvm-project/pull/230840): `[AArch64][MachineOutliner]` Allow valid call sequences to be outlined as thunks when Pointer Authentication (PAC-RET) is enabled.
- **Merged** [#245338](https://github.com/llvm/llvm-project/pull/245338): `[AArch64][SME]` Prevent trailing debug instructions (`DBG_VALUE`) from splitting extra basic blocks in `expandConditionalPseudo`.
- **Merged** [#245573](https://github.com/llvm/llvm-project/pull/245573): `[InstCombine]` Do not constant fold `musttail` calls with side effects unless trivially dead.
- **Merged** [#251141](https://github.com/llvm/llvm-project/pull/251141): `[InstCombine]` Drop stale parameter attributes when folding AES intrinsics (`aese`/`aesd`) by creating a fresh `CallInst`.
- **In review** [#243252](https://github.com/llvm/llvm-project/pull/243252) (AArch64 BTI indirect call outlining), [#245695](https://github.com/llvm/llvm-project/pull/245695) (Clang `-Wreorder` assertion fix).

### Envoy Proxy (`envoyproxy/envoy`)
- **Merged** [#48820](https://github.com/envoyproxy/envoy/pull/48820): Use HTTP/2 downstream protocol for Envoy's internal async gRPC client on `use_downstream_protocol_config` clusters.
- **In review** [#49339](https://github.com/envoyproxy/envoy/pull/49339) (`http_inspector` fast-fail on malformed whitespace/control chars), [#48706](https://github.com/envoyproxy/envoy/pull/48706) (`ext_proc` standalone override on response path), [#49544](https://github.com/envoyproxy/envoy/pull/49544) (`upstream_cx_total` double-counting fix).

---

## Selected Projects

| Project | Stack | Summary |
| :--- | :--- | :--- |
| **[E-Commerce Microservices](https://github.com/MazenEwiss/e-commerce)** | Java, Spring Boot, Spring Cloud, Docker, PostgreSQL | Inventory, Shop, and Wallet microservices with Netflix Eureka discovery, Spring Cloud API Gateway, and Docker Compose (built during ejada Systems DCX Advanced Backend program). |
| **[Hankers Social Platform](https://github.com/SWEProject25/cross-platform)** | Flutter, Dart, TypeScript | Lead mobile engineer (30+ merged PRs): timelines, nested replies, quotes/reposts, hashtags, client-side video compression, and offline caching. |
| **[Distributed Web Search Engine](https://github.com/MazenEwiss/aptProject)** | Java, Spring Boot, Multi-threading, NLP | Multi-threaded web crawler (robots.txt politeness, URL frontier), inverted index with Porter stemming, and TF-IDF + PageRank scoring. |
| **[Stall 3alda2ery RISC CPU](https://github.com/KarimmYasser/stall_3alda2ery)** | VHDL, ModelSim, Python | 32-bit 5-stage pipelined RISC processor (1 MB unified memory, 20+ instruction ISA) with EX/MEM & MEM/WB data forwarding, branch prediction, and custom Python assembler. |
| **[VLSI 2D Convolution Accelerator](https://github.com/MazenEwiss/VLSI_Project)** | Verilog HDL, ModelSim | Synthesizable 2D convolution engine with sliding-window line buffers, parallel MAC arrays, and self-checking verification testbenches. |
| **[LIMO Cup Autonomous Robot](https://github.com/MazenEwiss/limo_cup)** | C++, Python, ROS 1 Noetic, OpenCV | RGB-D perception pipeline, visual servoing docking, and 5-DOF arm trajectory execution for autonomous mobile manipulation. |

---

## Stack

- **Languages:** C, C++ (17/20), Java, Python, Dart, TypeScript, x86-64 / AArch64 Assembly, VHDL, Verilog HDL, Bash
- **Systems & Compilers:** LLVM/Clang, SIMD (SSE2/AVX2, NEON/SVE, AltiVec, RVV), Linux/POSIX, Meson, Autotools, CMake, Ninja
- **Backend & Cloud:** Envoy Proxy, gRPC, HTTP/2, Spring Boot, Spring Cloud (Eureka, API Gateway), Docker, PostgreSQL
- **Mobile & Robotics:** Flutter, ROS 1 Noetic, OpenCV, Gazebo
