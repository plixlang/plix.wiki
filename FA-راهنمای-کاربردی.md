# راهنمای کاربردی

برای APIهای عمومی نوع‌ها را واضح بنویسید؛ برای متغیرهای محلی ساده از inference استفاده کنید. تغییر مقدار را با `&mut self` صریح کنید و مثال‌ها را ابتدا با `plix check` و سپس با `run` و `build` بررسی کنید.

```plix
func average(a: float, b: float) -> float {
    return (a + b) / 2.0;
}
```
