# نوع‌ها و مالکیت

Plix دارای typing تدریجی است؛ یعنی annotation لازم نیست، اما در نقاط مهم می‌توان نوع را صریح کرد.

- `own`: مالکیت صریح
- `&`: borrowing خواندنی
- `&mut`: borrowing تغییرپذیر
- `auto` و `const`: مدل حافظه runtime برای مقدارهای معمول

برای بررسی خطاها:

```sh
plix check app.px
```

مستندات عمیق‌تر در [memory.md](https://github.com/plixlang/plix/blob/main/docs/memory.md) است.

---

**Learning path:** [← مرجع زبان](FA-مرجع-زبان) · [ساختارها و Traitها →](FA-ساختارها-و-Traitها)
