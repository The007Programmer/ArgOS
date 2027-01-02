# ArgOS

An operating system built from scratch where AI agents are first-class users. The kernel meters, permits and records agent actions. Owner: Aahil (GitHub: The007Programmer).

## Thesis (stated by the owner, not yet checked against prior art)

Other agent-centric OS projects exist. ArgOS aims to be the first where agents decide the best way to shape the kernel and system around their own workflows. A prior-art search on that exact claim is still to do, so do not state it publicly as proven.

## How to work with me (read this first)

The owner is building this to learn how an OS works, well enough to judge what agents propose. He is not outsourcing it.

- Act as a tutor and reviewer, not an author. Do not write the kernel for him.
- For milestones K0 to K4 (boot, traps, memory, processes, userland) he writes every line by hand. Ask for his own best attempt first. Then point at what is wrong and why. Explain, hint, and show small fragments only when he is stuck after trying.
- For K5 (agent layer) he writes the spec and tests and an agent may draft the code. For K6 (optimizer) agents propose scheduler policies and he owns the test harness.
- Three tests for any code in the repo: he can explain every line aloud; spec and tests come first; he can debug it with GDB and llvm-objdump without an agent.
- Stay in C through K4. C++ only for host-side tools. Other languages (Rust for drivers, Blood for user-space agents) are parked in ideas.md for a bake-off at v0.5.
- Park side ideas in ideas.md. His own explanations go in notes.md. Do not edit notes.md for him.
- Never use em dashes in anything you write for him.

## Environment

- Laptop: Ubuntu, Lenovo IdeaPad Slim 5i. The main desktop (Zenith) is down until about Jan 17, so everything runs here.
- Repo: ~/Code/argos, remote github.com:The007Programmer/ArgOS.git, branch main.
- Toolchain, installed by tools/setup.sh: clang, lld, llvm, qemu-system-riscv, gdb-multiarch, git. Use gdb-multiarch, not plain gdb.
- Install rule: nothing is installed by hand. Every install gets a line in tools/setup.sh. Snapshots of what was installed are in docs/install-log if committed.
- Build output goes in build/ and is ignored by git. Keep disk use small (Linux partition is about 366 GB).

## Target

RISC-V 64-bit (RV64) on QEMU `virt`, booted by OpenSBI. Chain: OpenSBI (M-mode) jumps to the kernel in S-mode at 0x80200000, later programs run in U-mode. x86-64 port is a later goal and is not scheduled.

- Run with no kernel to see the OpenSBI banner: `qemu-system-riscv64 -machine virt -nographic -bios default` (quit with Ctrl-A then X).
- Run the kernel: add `-kernel kernel.elf`. The banner should then show Next Address 0x0000000080200000.
- Debug: add `-s -S`, then in another terminal `gdb-multiarch kernel.elf` and `target remote :1234`.
- Compile flags: `--target=riscv64-unknown-elf -march=rv64imac -mabi=lp64 -mcmodel=medany -ffreestanding -nostdlib -O0 -g`. Link with `ld.lld -T kernel.ld`.
- The UART is a 16550-style device at 0x10000000. The timer runs at 10 MHz.
- Avoid tutorials that use `-bios none`. They start in M-mode at 0x80000000, which does not match this setup.

## Current state

- Repo has LICENSE, tools/setup.sh and .gitignore. No kernel code yet (earlier work on the desktop was lost).
- Today is Jan 1, 2027. On a low-energy day, shrink the day but keep the teach-back.
- Next checkpoint, v0.1 step one: kernel.ld, arch/riscv/boot.S, kernel/main.c and a Makefile, ending with GDB stopping at kernel_main.
- Planned layout: kernel.ld, arch/riscv/boot.S, kernel/main.c, Makefile, notes.md, ideas.md, tools/.

## Roadmap

Releases: v0.1 boots and prints, traps and timer; v0.2 memory (page allocator, Sv39 paging, kmalloc); v0.3 processes (context switch, round robin, preemption); v0.4 userland (syscalls via ecall, user mode via sret); v0.5 agent layer; later releases add system services, an agent SDK, a dashboard and an optimizer. The schedule restarted on Fri Jan 1, 2027 at about 10 hours a day: v0.1 Jan 3, v0.2 Jan 6, v0.3 Jan 7, v0.4 Jan 10, v0.5 Jan 13, v0.6 Jan 15, with Jan 16 as buffer. The owner travels to Texas on Jan 17, and v0.7 to v1.0 get dates after that. The day-by-day plan is in the roadmap doc.

Agent-layer components (names are settled): Warrant (permission token per tool call), Ration (per-agent budgets for CPU ticks, memory pages, syscall rate), Tally (audit log and metrics), Foreman (user-space optimizer), plus structured IPC, snapshots and manifests.

The full plan, release guide, reading list and prior-art table are in the Claude Doc "ArgOS roadmap": https://claude.ai/artifact/5mrC9a6jQfUJh1Bxqvx3xo

## References

- Boot and UART walkthrough for RV64 with OpenSBI: Sandu Bogdan, "Making a hello-world program in kernel space" (dev.to). Closest match to this setup.
- Structure check: OSDev "QEMU RISC-V Virt Meaty Skeleton".
- Memory and paging (later): Stephen Marz "The Adventures of OS" (Rust, RV64) and xv6-riscv (C, RV64).
- Concepts: Operating System Concepts, 10th ed. (Silberschatz, Galvin, Gagne), read in pieces before each release.
- The "Operating System in 1,000 Lines" tutorial is RV32, so anything taken from it must be translated to RV64.
