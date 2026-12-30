im bored but may add in documentation.

<img width="353" height="63" alt="image" src="https://github.com/user-attachments/assets/7f825afa-d116-4bcc-b541-6552450f2d73" />


## Documentation ^.^


# foxel

A code-virtualization and obfuscation experiment: a RISC-V (RV64IM) virtual machine written in Rust, plus a C++ toolchain that builds position-independent payloads for RISC-V and x64 targets.

> Work in progress. Parts of the code are scaffolding and the notes in this repo say so.

## Repository layout

```
.
├── README.md               this file
├── notes_for_nerds.txt     long-form design notes (dispatch, TCO tricks, VM exits)
├── foxel/                  Rust workspace
│   ├── libvm/              the RISC-V VM core
│   │   └── src/riscvm/     decoder, dispatch table, handlers, api, debug
│   └── misc/               shared utilities: key wrapper, crypto, MBA, macro fusion
└── sigils/                 C++ payload project and build driver
    ├── src/                entry points and subroutines
    ├── includes/           platform, sentry, utils and shared definitions
    ├── scripts/linker.ld   linker script
    ├── make.py             build driver (risc / x64 / clean)
    └── test/               test sources
```

## How it works

**The VM (`foxel/libvm`).** `VmState::new` takes a code buffer, an optional key bundle and a stack size, and gives you a VM that runs RV64IM code. Instructions are dispatched through a handler table indexed by the opcode bits, with one handler module per instruction family (branch, jal/jalr, load/store, ALU reg/imm for 32 and 64-bit, lui/auipc, fence, syscall). The handler table and dispatch macro live in `helpers.rs` and `macros.rs`.

**Dispatch.** The notes describe the design choices: a direct-threaded handler table instead of a `match` loop, with the two always-set low bits of RISC-V opcodes shifted out before indexing. The notes also cover how the code is arranged so LLVM emits tail calls between handlers, which Rust does not guarantee.

**VM exits.** Rather than relying on the payload to call an exit syscall, the VM places an `ebreak` on the stack at startup, so returning from the top-level function ends execution.

**Shared utilities (`foxel/misc`).** `KeyWrapper` holds the round keys, key and nonce used by `code_cryption`. The crate also includes a mixed-boolean-arithmetic module and a macro-fusion module, both referenced by the design notes as future work.

**Payload builder (`sigils`).** `make.py` compiles the C++ sources with clang using `-nostdlib`, `-fPIC`, LTO and a custom linker script, then extracts the `.text` section as raw shellcode. It targets `riscv64` (`rv64im`, through lld) and `x86_64-w64-mingw32`. Its `_start` entry point resolves the imports it needs at runtime.

## Building

Requirements: a recent Rust toolchain (edition 2024), clang with lld, Python 3.

```sh
# VM and utilities
cd foxel
cargo build --release

# payload builds
cd sigils
python3 make.py clean
python3 make.py risc     # bin/sigils.risc.elf + extracted shellcode
python3 make.py x64      # bin/sigils.x64.exe + extracted shellcode
```

## Status and known gaps

- `foxel/libvm/src/main.rs` is a driver stub. It includes a payload from a placeholder path (`INSERT_PATH_HERE`) and must be edited before it builds.
- The notes list unfinished items: callback support (`context_capture` / `context_restore`), opcode shuffling, a meson build, and turning the VM into a library with a clean FFI layer.
- The key material in `main.rs` is hard-coded test data.
- `sigils/Makefile.bak` is an older build file kept for reference. `make.py` is the current driver.

## Notes

This is a personal research project. The notes in `notes_for_nerds.txt` are informal and were written while the code was being developed.
