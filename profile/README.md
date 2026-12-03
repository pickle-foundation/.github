# Pickle Foundation

**Building PickleScript. A programming language with its own compiler, runtime, and native toolchain.**

Pickle Foundation is the home of **PickleScript**, an independently developed, self-hosted programming language designed to own its entire compilation pipeline.

No LLVM dependency. No Rust toolchain required for normal development or compilation. No reliance on an external language ecosystem to do the heavy lifting.

Just PickleScript.

---

## 🥒 PickleScript

PickleScript is a statically typed, compiled programming language with a custom compiler and native execution toolchain.

Its goal is simple: build a language where the compiler, runtime, standard library, and tooling are all part of one cohesive ecosystem.

### What makes it different?

- **Self-hosted compiler** — PickleScript compiles itself.
- **Custom compiler infrastructure** — lexer, parser, type checker, IR, optimizer, and native code generation.
- **Native machine code** — generates native executables without depending on LLVM.
- **Custom object and executable tooling** — its own COFF writer and PE linker, with ELF support under development.
- **Built-in runtime** — memory management, collections, strings, threading, synchronization, and more.
- **Standard library** — functionality designed around PickleScript rather than inherited from another language.
- **Native multithreading** — designed to run concurrent workloads without relying on a global execution lock.

## Philosophy

We believe a programming language should be more than syntax layered on top of someone else's compiler.

PickleScript is built around a few principles:

- **Own the stack.** The language should control its compiler, runtime, and generated code.
- **Keep it native.** Produce executables that run directly on the target platform.
- **Avoid unnecessary dependencies.** A compiler should not require an entire external compiler ecosystem.
- **Make development practical.** Good syntax, useful standard libraries, and predictable behavior matter.
- **Build for independence.** The toolchain should be capable of building and maintaining itself.

## Platform support

The compiler and runtime are being developed with portability in mind.

| Target | Status |
|---|---|
| Windows x86-64 | Active |
| Linux x86-64 | In development |
| Additional architectures and operating systems | Planned |

Platform support is developed through separate compiler-target and runtime-OS boundaries, rather than scattering platform-specific conditionals throughout the codebase.

## Repositories

| Project | Description |
|---|---|
| [PickleScript](https://github.com/pickle-foundation/picklescript) | Main language, self-hosted compiler, runtime, and standard library |
| [PickleScript-Legacy-Compiler](https://github.com/pickle-foundation/Picklescript-Legacy-Compiler) | Original bootstrap compiler (the SEED) that started the PickleScript toolchain |

More projects and tooling will live under this organization as the ecosystem grows.

## Package ecosystem

PickleScript has its own package registry, allowing developers to publish and distribute reusable packages.

**Registry:** [https://picklescript.dpdns.org/api/packages](https://picklescript.dpdns.org/packages)

## Community

PickleScript is an open-source project built for developers who enjoy understanding and owning the technology they use.

Contributions, bug reports, ideas, and constructive feedback are welcome.

- [Explore PickleScript](https://github.com/pickle-foundation/picklescript)
- [Browse the source code](https://github.com/pickle-foundation/picklescript)

---

<sub>Pickle Foundation — Independent language development. Built from the ground up.</sub>
