# نصب Plix

## فایل Release

از بخش [Releases](https://github.com/plixlang/plix/releases) فایل مناسب سیستم‌عامل را دانلود کنید، پوشه `bin` را به `PATH` اضافه کنید و سپس اجرا کنید:

```sh
plix --version
```

در PowerShell:

```powershell
$env:Path += ";$PWD\bin"
plix --version
```

## Docker

```sh
docker run --rm plixlang/plix:latest --version
docker run --rm -v "$PWD:/work" -w /work plixlang/plix:latest plix run app.px
```

## ساخت از source

Rust پایدار و یک C linker لازم است:

```sh
cargo build --release --locked
./target/release/plix --version
```

Python فقط برای استفاده از Python FFI لازم است. جزئیات وابستگی‌های هر سیستم در [راهنمای نصب اصلی](https://github.com/plixlang/plix/blob/main/docs/install.md) آمده است.

---

**Learning path:** [← شروع کار](FA-Getting-Started) · [مبانی زبان →](FA-مبانی-زبان)
