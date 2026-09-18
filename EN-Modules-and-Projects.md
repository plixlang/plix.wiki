# Modules and Projects | ماژول‌ها و پروژه‌ها

A project may contain `plix.toml`, which lets the CLI discover its entry point and test paths. Keep application code, examples, and tests separate so each can be run independently.

یک پروژه می‌تواند فایل `plix.toml` داشته باشد تا نقطه ورود و مسیر تست‌ها برای CLI مشخص شود. کد برنامه، exampleها و testها را جدا نگه دارید.

A useful layout is:

```text
project/
  plix.toml
  src/
  examples/
  tests/
```

For repository-level conventions, see [tooling documentation](https://github.com/plixlang/plix/blob/main/docs/tooling.md).

---

**Learning path:** [← Structs, Traits, and Methods](EN-Structs-Traits-and-Methods) · [Testing and Tooling →](EN-Testing-and-Tooling)
