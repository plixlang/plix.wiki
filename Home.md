# Plix

Plix is a small, fast, gradually typed programming language implemented in Rust. It provides both an interpreter for quick iteration and a native compiler powered by [Cranelift](https://cranelift.dev/).

The current development release is **v0.10.1**. Plix source files use the `.px` extension.

## What Plix provides

- **Gradual typing:** type annotations are optional, while the checker reports provable type mismatches.
- **Two execution paths:** run programs with the interpreter or compile them to native executables.
- **Ownership and borrowing:** use `own`, `&`, and `&mut` where static ownership and borrowing checks are needed.
- **Data-oriented object features:** define `struct`, `impl`, and `trait` without class-style data inheritance.
- **Modern language features:** functions, closures, arrays, objects, pattern matching, loops, modules, string interpolation, slicing, and errors.
- **Optional Python FFI:** access CPython libraries from Plix when the FFI requirements are installed.

## Quick example

```plix
func fib(n: int) -> int {
    if (n <= 1) { return n; }
    return fib(n - 1) + fib(n - 2);
}

say("fib(20) = ${fib(20)}");
```

Save the program as `app.px` and run it with:

```sh
plix run app.px
```

To compile a native executable:

```sh
plix build app.px -o app
./app
```

## Main commands

| Command | Description |
| --- | --- |
| `plix run <file.px>` | Interpret a program. |
| `plix build <file.px> -o <file>` | Compile a native executable. |
| `plix exec <file.px>` | Compile and run natively. |
| `plix check <file.px>` | Parse, type-check, and ownership-check. |
| `plix test` | Run Plix test suites. |
| `plix fmt` | Format Plix source. |
| `plix lint` | Run built-in lint diagnostics. |
| `plix repl` | Start the interactive shell. |

## Build from source

Plix requires a current stable Rust toolchain and a host C linker for native executables:

```sh
cargo build --release --locked
./target/release/plix --version
```

## Learn more

- [Main repository](https://github.com/plixlang/plix)
- [Documentation in the repository](https://github.com/plixlang/plix/tree/main/docs)
- [Grammar reference](https://github.com/plixlang/plix/blob/main/docs/grammar.md)
- [Standard library](https://github.com/plixlang/plix/blob/main/docs/stdlib.md)
- [Installation guide](https://github.com/plixlang/plix/blob/main/docs/install.md)
- [Roadmap to v1.0.0](https://github.com/plixlang/plix/blob/main/plix_roadmap_1_0_0.md)

Plix is released under the [MIT License](https://github.com/plixlang/plix/blob/main/LICENSE).
