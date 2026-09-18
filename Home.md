# Plix Learning Hub | مرکز یادگیری Plix

Plix is a small, fast, gradually typed programming language implemented in Rust. It combines a readable interpreter with a native compiler built on Cranelift. This wiki is a progressive guide: each page introduces one idea, shows a runnable example, and points to the deeper reference in the repository.

Plix یک زبان برنامه‌نویسی کوچک، سریع و دارای typing تدریجی است که با Rust پیاده‌سازی شده. این ویکی از مفاهیم پایه شروع می‌کند و تا مدل اجرای native، مالکیت، تست و FFI پیش می‌رود.

## Recommended order | ترتیب پیشنهادی

1. [Getting Started](Getting-Started) — نصب، اجرای CLI و اولین برنامه
2. [Language Basics](Language-Basics) — syntax، مقدارها، تابع و کنترل جریان
3. [Types and Ownership](Types-and-Ownership) — قراردادهای نوع و مدیریت حافظه
4. [Structs, Traits, and Methods](Structs-Traits-and-Methods) — طراحی داده و رفتار
5. [Modules and Projects](Modules-and-Projects) — سازمان‌دهی پروژه
6. [Testing and Tooling](Testing-and-Tooling) — workflow توسعه و کیفیت
7. [Python FFI](Python-FFI) — استفاده اختیاری از Python
8. [Runtime Model](Runtime-Model) — تفاوت interpreter و native
9. [Cookbook](Cookbook) — الگوهای کوچک و کاربردی

## How to read these pages | روش مطالعه

Run examples with the interpreter first, then validate them with `plix check`. Once the behavior is clear, compile them with `plix build` and compare the result. This workflow mirrors the project's own parity testing.

ابتدا مثال‌ها را با interpreter اجرا کنید، سپس با `plix check` بررسی کنید و در پایان با `plix build` خروجی native بگیرید. خطاها را بخوانید و به جای حذف annotation یا ownership rule، علت طراحی آن را پیدا کنید.

## Project status | وضعیت پروژه

The current development release is **v0.10.1**. The project is stabilizing its public API and native ABI on the road to v1.0.0. Check the main repository's changelog for changes between releases.

- [Source repository](https://github.com/plixlang/plix)
- [Grammar reference](https://github.com/plixlang/plix/blob/main/docs/grammar.md)
- [Standard library](https://github.com/plixlang/plix/blob/main/docs/stdlib.md)
- [Installation](https://github.com/plixlang/plix/blob/main/docs/install.md)
- [Security model](https://github.com/plixlang/plix/blob/main/docs/security.md)
