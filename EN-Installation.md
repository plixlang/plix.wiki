# Installation | نصب

> **Version note:** examples target Plix **v0.10.1**. Features may change before v1.0.0.

## Release archive

Download the archive for your platform from [GitHub Releases](https://github.com/plixlang/plix/releases), extract it, add `bin/` to `PATH`, and run `plix --version`.

Linux/macOS:
```sh
export PATH="$PWD/bin:$PATH"
plix --version
```
Windows PowerShell:
```powershell
$env:Path += ";$PWD\bin"
plix --version
```

## Docker
```sh
docker run --rm plixlang/plix:latest --version
docker run --rm -v "$PWD:/work" -w /work plixlang/plix:latest plix run app.px
```
Use a version tag instead of `latest` for reproducible builds.

## Build from source

Install a current stable Rust toolchain and a host C linker, then:
```sh
cargo build --release --locked
./target/release/plix --version
```
Python is not required unless using the optional Python FFI. If a linker error occurs, install the platform's standard C build tools and retry.

For platform-specific requirements, see the repository's [install guide](https://github.com/plixlang/plix/blob/main/docs/install.md).

---

**Learning path:** [← Getting Started](EN-Getting-Started) · [Language Reference →](EN-Language-Reference)
