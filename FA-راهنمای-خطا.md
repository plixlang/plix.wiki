# راهنمای خطا

ابتدا اجرا کنید:

```sh
plix check app.px
```

- **Type mismatch:** نوع مقدار یا annotationها سازگار نیستند.
- **Borrow conflict:** دسترسی خواندنی و تغییرپذیر هم‌زمان ناسازگار است.
- **Unresolved symbol:** نام یا import پیدا نشده است.
- **Invalid pattern:** pattern با شکل مقدار سازگار نیست.
- **Linker error:** ابزارهای native سیستم ناقص‌اند.
- **Python FFI error:** وابستگی یا ABI مربوط به Python آماده نیست.

یک مثال کوچک بازتولیدکننده بسازید و آن را با `run` و `build` جداگانه بررسی کنید.

---

**Learning path:** [← کتابخانه استاندارد](FA-کتابخانه-استاندارد) · [تست و ابزارها →](FA-تست-و-ابزارها)
