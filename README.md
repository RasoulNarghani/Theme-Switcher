# Theme Switcher | تم سوییچر

[English](#english) · [فارسی](#فارسی)

---

## English

A small, self-contained theme switcher with three modes: **Light**, **Dark**, and **System**. It is a single HTML file with no dependencies.

### How it works

1. **Theme variables:** All colors and radii are CSS variables defined on `:root` (light) and `:root[data-theme="dark"]` (dark), matching `root.css`.
2. **Switching:** Selecting a radio button sets the `data-theme` attribute on `<html>` to `light` or `dark`. The variables change instantly, and every element using them updates with a smooth transition.
3. **System mode:** Reads `prefers-color-scheme` through `matchMedia`. While "System" is selected, the page follows the device theme and updates live if the device theme changes.
4. **Persistence:** The chosen option (`light`, `dark` or `system`) is saved in `localStorage` under `theme-preference` and restored on the next visit. Default is `system`.
5. **Background:** The `<body>` has the `.background` class, which draws three radial gradients mixed from `--accent`, `--success` and `--warning`. Since those variables change with the theme, the whole background changes too.
6. **Slider:** The pill indicator is an absolutely positioned `.slider` element. Its width is one third of the track, and `:checked ~ .slider` moves it with `translateX(0% / 100% / 200%)`.

### Structure

```
theme-switcher.html
├── <style>
│   ├── root.css variables (light / dark / .background)
│   └── component styles (.container, .theme-switch, .content)
├── <body class="background">
│   ├── .theme-switch  (3 radio inputs + labels + .slider)
│   └── .content       (demo card)
└── <script>           (applyTheme, localStorage, matchMedia)
```

### Customizing

- **Colors:** edit the variables in the `:root` and `:root[data-theme="dark"]` blocks.
- **Size:** change `--shell-width` and `--shell-max-width`, plus the font sizes in `.theme-switch label` and `.content`.
- **Animation speed:** change `transition` on `.slider`.
- **Background:** edit the gradients inside `.background`.
- **Adding a mode:** add a radio and label, a matching `#id:checked ~ .slider` rule, and change the grid to `repeat(N, 1fr)` and the slider width to `calc((100% - 8px) / N)`.

### Usage

Open `theme-switcher.html` in any modern browser. No build step or server is needed.

---

<div dir="rtl">

## فارسی

یک تم سوییچر کوچک و مستقل با سه حالت **Light**، **Dark** و **System**. فقط یک فایل HTML است و به هیچ کتابخانه‌ای نیاز ندارد.

### نحوه‌ی کار

۱. **متغیرهای تم:** همه‌ی رنگ‌ها و شعاع‌ها به‌صورت متغیر CSS روی `:root` (روشن) و `:root[data-theme="dark"]` (تیره) تعریف شده‌اند و با `root.css` یکی هستند.

۲. **تغییر تم:** با انتخاب هر گزینه، مقدار `data-theme` روی تگ `<html>` برابر `light` یا `dark` می‌شود. متغیرها فوراً عوض می‌شوند و همه‌ی المان‌ها با یک ترنزیشن نرم به‌روز می‌شوند.

۳. **حالت System:** با `matchMedia` مقدار `prefers-color-scheme` خوانده می‌شود. وقتی «System» انتخاب شده باشد، صفحه تم دستگاه را دنبال می‌کند و اگر تم دستگاه تغییر کند، همان لحظه عوض می‌شود.

۴. **ذخیره‌سازی:** گزینه‌ی انتخاب‌شده (`light`، `dark` یا `system`) با کلید `theme-preference` در `localStorage` ذخیره می‌شود و دفعه‌ی بعد برمی‌گردد. مقدار پیش‌فرض `system` است.

۵. **پس‌زمینه:** `<body>` کلاس `.background` دارد که سه گرادیانت شعاعی از ترکیب `--accent`، `--success` و `--warning` می‌سازد. چون این متغیرها با تم عوض می‌شوند، کل پس‌زمینه هم تغییر می‌کند.

۶. **اسلایدر:** نشانگر قرصی یک المان `.slider` با موقعیت absolute است. عرضش یک‌سوم نوار است و با `:checked ~ .slider` به کمک `translateX(0% / 100% / 200%)` جابه‌جا می‌شود.

### ساختار

```
theme-switcher.html
├── <style>
│   ├── متغیرهای root.css (روشن / تیره / .background)
│   └── استایل کامپوننت‌ها (.container, .theme-switch, .content)
├── <body class="background">
│   ├── .theme-switch  (۳ رادیو + لیبل + .slider)
│   └── .content       (کارت نمونه)
└── <script>           (applyTheme, localStorage, matchMedia)
```

### شخصی‌سازی

- **رنگ‌ها:** متغیرهای بلوک‌های `:root` و `:root[data-theme="dark"]` را ویرایش کنید.
- **اندازه:** `--shell-width` و `--shell-max-width` و اندازه‌ی فونت در `.theme-switch label` و `.content` را تغییر دهید.
- **سرعت انیمیشن:** `transition` را در `.slider` تغییر دهید.
- **پس‌زمینه:** گرادیانت‌های داخل `.background` را ویرایش کنید.
- **افزودن حالت جدید:** یک رادیو و لیبل اضافه کنید، یک قانون `#id:checked ~ .slider` بنویسید، و گرید را `repeat(N, 1fr)` و عرض اسلایدر را `calc((100% - 8px) / N)` کنید.

### استفاده

فایل `theme-switcher.html` را در هر مرورگر مدرن باز کنید. نیازی به build یا سرور نیست.

</div>
