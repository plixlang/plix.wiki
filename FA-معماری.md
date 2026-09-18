# معماری Plix

```text
source (.px)
  -> lexer
  -> parser / AST
  -> type checker
  -> ownership checker
  -> interpreter یا Cranelift backend
  -> runtime
  -> خروجی یا executable native
```

پوشه `src` شامل CLI، parser، checker، interpreter و native code generator است. پوشه `rt` runtime داخلی را نگه می‌دارد و `tests` شامل suiteها، parity test و fuzzing است.

---

**Learning path:** [← تست و ابزارها](FA-تست-و-ابزارها) · [توسعه کامپایلر →](FA-توسعه-کامپایلر)
