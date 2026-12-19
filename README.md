# DesktopColorPicker

ابزار قدیمی ویندوز برای برداشتن رنگ یک پیکسل از صفحه. ذره‌بین محل نشانگر را بزرگ می‌کند و پیش‌نمایش، مقدارهای RGB و کد رنگ را نشان می‌دهد. نمایش پیکسل هدف و موقعیت نشانگر قابل تنظیم است.

## استفاده

نشانگر را روی بخش موردنظر ببرید و رنگ را با کلیک روی ذره‌بین متحرک انتخاب کنید. نتیجه در پنل رنگ انتخاب‌شده و کادرهای RGB و کد رنگ دیده می‌شود.

## ساخت روی ویندوز

1. [DesktopColorPicker.sln](colorpicker/DesktopColorPicker.sln) را در Visual Studio با ابزارهای توسعهٔ دسکتاپ ‎.NET باز کنید.
2. وابستگی NuGet را بازیابی کنید: [`MetroModernUI` نسخهٔ 1.4.0.0](colorpicker/packages.config).
3. پروژهٔ `DesktopColorPicker` را Build و Run کنید.

این یک پروژهٔ قدیمی Windows Forms است، نه پروژهٔ SDK-style؛ برای ساخت ممکن است به ابزار ساخت و بستهٔ هدف‌گذاری ‎.NET Framework سازگار با پروژه نیاز باشد. بیلد روی نسخه‌های جدید Visual Studio تأیید نشده است. پوشهٔ `Backup` برای راه‌اندازی پروژهٔ جاری لازم نیست.

## کد و اعتبار

- [رابط و ثبت رنگ](colorpicker/GUI.cs) · [کنترل ذره‌بین](colorpicker/MagnifyingGlass.cs)
- اعتبار ثبت‌شده در [AssemblyInfo](colorpicker/Properties/AssemblyInfo.cs): **Copyright © 2007 Andreas Zimmermann**.
