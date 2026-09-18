# شروع کار با Plix

فایل‌های Plix پسوند `.px` دارند. پس از نصب، نسخه را بررسی کنید:

```sh
plix --version
```

اولین برنامه:

```plix
func greet(name: string) -> string {
    return "Hello, ${name}!";
}

say(greet("Plix"));
```

اجرا:

```sh
plix run hello.px
plix check hello.px
plix build hello.px -o hello
```

ابتدا از `run` برای بازخورد سریع استفاده کنید و سپس با `build` خروجی native بسازید.

---

**Learning path:** [← مرکز یادگیری](FA-Home) · [نصب →](FA-Installation)
