# Getting Started | شروع کار

## Install | نصب

Download a release archive, place `bin/plix` (or `bin/plix.exe`) on your `PATH`, then verify it:

```sh
plix --version
```

برای ساخت از کد منبع، Rust پایدار و linker سیستم لازم است:

```sh
cargo build --release --locked
./target/release/plix --version
```

Docker is also available:

```sh
docker run --rm plixlang/plix:latest --version
```

## Your first program | اولین برنامه

Create `hello.px`:

```plix
func greet(name: string) -> string {
    return "Hello, ${name}!";
}

say(greet("Plix"));
```

Run it:

```sh
plix run hello.px
```

برای ساخت فایل native:

```sh
plix build hello.px -o hello
./hello
```

`plix run` برای iteration سریع و خطاهای خوانا مناسب است؛ `plix build` خروجی اجرایی native تولید می‌کند.

---

**Learning path:** [← Learning Hub](EN-Home) · [Installation →](EN-Installation)
