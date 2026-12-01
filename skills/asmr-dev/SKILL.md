---
name: asmr-dev
description: Write, debug, and verify safe zero-libc x86_64 GNU Assembler (`gas`) code in the `asmr` ecosystem. Covers SysV AMD64 ABI invariants, `asff` static safety rules (`S001–S012`, `A001`), COMDAT libraries, and `asmr` CLI workflows.
---

# `asmr-dev` — Safe x86_64 Assembly Development in `asmr`

## Core Tooling Commands

```sh
asmr sync                 # Fetch, SHA-256 verify, and hardlink dependencies into .asmr/
asmr build                # Assemble & link zero-libc static ELF binary into target/<name>
asmr run [args...]        # Build and execute the current binary package
asmr add <lib>            # Add a library dependency (rejects kind="bin")
asmr x <bin> [args...]    # Ephemerally execute a binary package (alias: asmrx)
asmr install <bin>        # Install a binary package to ~/.local/bin
asff check                # Run static safety verifier (S001-S012, A001, I001, N001, ...)
asff format               # Format assembly files to canonical 4-space style
```

## Non-Negotiable Safety Rules (Verified by `asff`)

1. **Balanced stack & callee-saved registers (`S001`, `S002`, `S003`)**:
   - Every `pushq` / `subq $N, %rsp` must be balanced before `ret` on ALL control-flow paths.
   - Save and restore `%rbx`, `%rbp`, `%r12`, `%r13`, `%r14`, `%r15` in strict LIFO order.
   - Never clobber callee-saved subregisters (`%ebx`, `%bl`, `%r12d`, `%r15b`, etc.) without saving the full 64-bit register.
2. **Never `ret` from `_start` (`S004`)**:
   - `_start` has no return address on the stack; always terminate with `SYS_LINUX_EXIT` (`60`) or `SYS_LINUX_EXIT_GROUP` (`231`).
3. **`syscall` clobbers `%rcx` and `%r11` (`S005`)**:
   - Never read `%rcx` or `%r11` after `syscall` without reloading them first (including implicit `%rcx` reads in `rep`/`loop`).
4. **Immediate `$` prefix (`S006`)**:
   - Always write `$0`, `$1`, `$SYS_LINUX_WRITE` — bare `movq 1, %rax` dereferences memory address `0x1` and segfaults.
5. **Prepare `%rdx` before `div`/`idiv` (`S007`)**:
   - Always `xorq %rdx, %rdx` (unsigned) or `cqto` (signed) before `divq`/`idivq`.
6. **W^X & Privileged Instructions (`S008`, `S009`)**:
   - Never create writable+executable sections (`"awx"`). Never emit `int $0x80`, `hlt`, `cli`, `sti`.
7. **No implicit function fallthrough (`S010`)**:
   - End every function cleanly with `ret`, `jmp`, or `syscall` exit.
8. **Assembler verification (`A001`)**:
   - All `.s` and `.inc` files must assemble cleanly with `as --fatal-warnings -I .asmr/include -o /dev/null`.

## Inline Escape Hatch

Only when a deliberate low-level construct triggers a false positive, annotate that single line with `# asff: allow` and explain why.
