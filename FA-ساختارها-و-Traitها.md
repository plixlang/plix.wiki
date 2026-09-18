# ساختارها و Traitها

```plix
struct Vec2 { x: float, y: float }

impl Vec2 {
    func norm2(&self) -> float {
        return self.x * self.x + self.y * self.y;
    }
}
```

`struct` داده را تعریف می‌کند، `impl` رفتار را اضافه می‌کند و `trait` قابلیت مشترک را مشخص می‌کند. Plix از وراثت داده‌ای کلاس‌محور استفاده نمی‌کند و composition را ترجیح می‌دهد.

---

**Learning path:** [← نوع‌ها و مالکیت](FA-نوع-ها-و-مالکیت) · [ماژول‌ها و پروژه‌ها →](FA-ماژول-ها-و-پروژه-ها)
