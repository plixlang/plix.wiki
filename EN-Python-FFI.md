# Python FFI | اتصال به Python

Plix optionally exposes CPython through its FFI. A program can import a Python package with syntax such as:

```plix
import py "numpy" as np;
```

This feature requires a compatible Python installation and the native FFI prerequisites. It is deliberately optional: programs that do not use Python FFI do not need Python merely to build the core toolchain.

این قابلیت اختیاری است و باید با احتیاط استفاده شود؛ وابستگی Python، ABI و مدیریت خطا را در محیط مقصد از قبل بررسی کنید. راهنمای کامل در [Python FFI documentation](https://github.com/plixlang/plix/blob/main/docs/ffi-python.md) قرار دارد.

---

**Learning path:** [← Compiler Development](EN-Compiler-Development) · [FAQ →](EN-FAQ)
