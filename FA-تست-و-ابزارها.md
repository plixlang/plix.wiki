# تست و ابزارها

```sh
plix check app.px
plix fmt --check app.px
plix lint app.px
plix test
plix run app.px
plix build app.px -o app
```

در پروژه اصلی نیز از `cargo check --workspace --locked` و `cargo test --workspace --locked` استفاده می‌شود. تست‌های release خروجی interpreter و native را مقایسه می‌کنند.

---

**Learning path:** [← راهنمای خطا](FA-راهنمای-خطا) · [معماری →](FA-معماری)
