# توسعه کامپایلر

مسیر front end از lexer و parser شروع می‌شود و سپس type checking، ownership checking و semantic analysis انجام می‌گیرد. مسیر interpreter مستقیماً representation بررسی‌شده را اجرا می‌کند؛ backend native آن را به Cranelift IR تبدیل و با runtime لینک می‌کند.

تغییرات compiler باید با تست parity، negative test و تست‌های release همراه باشند. ABI runtime و symbolهای `plix_*` را پیش از تغییر از changelog مربوط بررسی کنید.

---

**Learning path:** [← معماری](FA-معماری) · [راهنمای کاربردی →](FA-راهنمای-کاربردی)
