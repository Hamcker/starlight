---
title: مرجع بازنویسی‌ها
description: مروری بر کامپوننت‌ها و props کامپوننت‌هایی که بازنویسی (override) آن‌ها در Starlight پشتیبانی می‌شود.
tableOfContents:
  maxHeadingLevel: 4
---

می‌توانید کامپوننت‌های داخلی Starlight را با دادن مسیر کامپوننت‌های جایگزین در گزینه پیکربندی [`components`](/fa/reference/configuration/#components) بازنویسی کنید.
این صفحه همه کامپوننت‌هایی را که می‌توان بازنویسی کرد فهرست می‌کند و به پیاده‌سازی پیش‌فرض آن‌ها در GitHub لینک می‌دهد.

در [راهنمای بازنویسی کامپوننت‌ها](/fa/guides/overriding-components/) بیشتر بخوانید.

## کامپوننت‌ها

### بخش head

این کامپوننت‌ها داخل عنصر `<head>` هر صفحه رندر می‌شوند.
آن‌ها فقط باید شامل [عنصرهای مجاز داخل `<head>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head#see_also) باشند.

#### `Head`

**کامپوننت پیش‌فرض:** [`Head.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Head.astro)

کامپوننتی که داخل `<head>` هر صفحه رندر می‌شود.

این کامپوننت را فقط به‌عنوان آخرین راه‌حل بازنویسی کنید.
در صورت امکان، برای سفارشی کردن داده‌هایی که کامپوننت پیش‌فرض رندر می‌کند، از [گزینه پیکربندی `head`](/fa/reference/configuration/#head)، [فیلد `head` در frontmatter](/fa/reference/frontmatter/#head) یا یک [middleware داده‌های مسیر](/fa/guides/route-data/#customizing-route-data) استفاده کنید.

#### `ThemeProvider`

**کامپوننت پیش‌فرض:** [`ThemeProvider.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/ThemeProvider.astro)

کامپوننتی که داخل `<head>` رندر می‌شود و پشتیبانی از تم تیره/روشن را راه‌اندازی می‌کند.
پیاده‌سازی پیش‌فرض یک اسکریپت درون‌خطی دارد که هنگام بارگذاری صفحه تم را تنظیم می‌کند.

---

### دسترس‌پذیری

#### `SkipLink`

**کامپوننت پیش‌فرض:** [`SkipLink.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/SkipLink.astro)

کامپوننتی که به‌عنوان اولین عنصر داخل `<body>` رندر می‌شود و برای دسترس‌پذیری به محتوای اصلی صفحه لینک می‌دهد.
پیاده‌سازی پیش‌فرض تا زمانی که کاربر با کلید Tab روی آن تمرکز نکند پنهان است.

---

### چیدمان

این کامپوننت‌ها مسئول چیدن کامپوننت‌های Starlight و مدیریت نمای صفحه در اندازه‌های مختلف (breakpoints) هستند.
بازنویسی آن‌ها پیچیدگی زیادی دارد.
در صورت امکان، یک کامپوننت سطح پایین‌تر را بازنویسی کنید.

#### `PageFrame`

**کامپوننت پیش‌فرض:** [`PageFrame.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/PageFrame.astro)  
**slotهای نام‌دار:** `header`, `sidebar`

کامپوننت چیدمانی که دور بیشتر محتوای صفحه قرار می‌گیرد.
پیاده‌سازی پیش‌فرض چیدمان header–نوار کناری–محتوای اصلی را راه‌اندازی می‌کند و slotهای نام‌دار `header` و `sidebar` را همراه با یک slot پیش‌فرض برای محتوای اصلی دارد.
همچنین [`<MobileMenuToggle />`](#mobilemenutoggle) را رندر می‌کند تا باز و بسته کردن نوار کناری در صفحه‌نمایش‌های کوچک (موبایل) ممکن شود.

#### `MobileMenuToggle`

**کامپوننت پیش‌فرض:** [`MobileMenuToggle.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/MobileMenuToggle.astro)

کامپوننتی که داخل [`<PageFrame>`](#pageframe) رندر می‌شود و مسئول باز و بسته کردن نوار کناری در صفحه‌نمایش‌های کوچک (موبایل) است.

#### `TwoColumnContent`

**کامپوننت پیش‌فرض:** [`TwoColumnContent.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/TwoColumnContent.astro)  
**slot نام‌دار:** `right-sidebar`

کامپوننت چیدمانی که دور ستون محتوای اصلی و نوار کناری سمت راست (فهرست مطالب) قرار می‌گیرد.
پیاده‌سازی پیش‌فرض جابه‌جایی بین چیدمان تک‌ستونی برای صفحه‌نمایش کوچک و چیدمان دوستونی برای صفحه‌نمایش بزرگ‌تر را مدیریت می‌کند.

---

### سربرگ (header)

این کامپوننت‌ها نوار ناوبری بالای Starlight را رندر می‌کنند.

#### `Header`

**کامپوننت پیش‌فرض:** [`Header.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Header.astro)

کامپوننت header که بالای هر صفحه نمایش داده می‌شود.
پیاده‌سازی پیش‌فرض این‌ها را نمایش می‌دهد: [`<SiteTitle />`](#sitetitle)، [`<Search />`](#search)، [`<SocialIcons />`](#socialicons)، [`<ThemeSelect />`](#themeselect) و [`<LanguageSelect />`](#languageselect).

#### `SiteTitle`

**کامپوننت پیش‌فرض:** [`SiteTitle.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/SiteTitle.astro)

کامپوننتی که در ابتدای header وب‌سایت رندر می‌شود و عنوان وب‌سایت را نمایش می‌دهد.
پیاده‌سازی پیش‌فرض منطق نمایش لوگوهای تعریف‌شده در پیکربندی Starlight را هم دارد.

#### `Search`

**کامپوننت پیش‌فرض:** [`Search.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Search.astro)

کامپوننتی که رابط کاربری جست‌وجوی Starlight را رندر می‌کند.
پیاده‌سازی پیش‌فرض شامل دکمه موجود در header و کد نمایش پنجره جست‌وجو بعد از کلیک و بارگذاری [رابط کاربری Pagefind](https://pagefind.app/) است.

وقتی [`pagefind`](/fa/reference/configuration/#pagefind) غیرفعال باشد، کامپوننت جست‌وجوی پیش‌فرض رندر نمی‌شود.
اما اگر `Search` را بازنویسی کنید، کامپوننت سفارشی شما همیشه رندر می‌شود، حتی اگر گزینه پیکربندی `pagefind` برابر `false` باشد.
به این ترتیب می‌توانید هنگام غیرفعال کردن Pagefind، رابط کاربری یک سرویس جست‌وجوی جایگزین را اضافه کنید.

#### `SocialIcons`

**کامپوننت پیش‌فرض:** [`SocialIcons.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/SocialIcons.astro)

کامپوننتی که در header وب‌سایت رندر می‌شود و لینک‌های شبکه‌های اجتماعی را با آیکون نشان می‌دهد.
پیاده‌سازی پیش‌فرض برای رندر آیکون‌ها و لینک‌ها از گزینه [`social`](/fa/reference/configuration/#social) در پیکربندی Starlight استفاده می‌کند.

#### `ThemeSelect`

**کامپوننت پیش‌فرض:** [`ThemeSelect.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/ThemeSelect.astro)

کامپوننتی که در header وب‌سایت رندر می‌شود و به کاربران اجازه می‌دهد طرح رنگ دلخواه خود را انتخاب کنند.

#### `LanguageSelect`

**کامپوننت پیش‌فرض:** [`LanguageSelect.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/LanguageSelect.astro)

کامپوننتی که در header وب‌سایت رندر می‌شود و به کاربران اجازه می‌دهد زبان را تغییر دهند.

---

### نوار کناری سراسری

نوار کناری سراسری Starlight شامل ناوبری اصلی وب‌سایت است.
در صفحه‌نمایش‌های باریک، این نوار پشت یک منوی کشویی پنهان می‌شود.

#### `Sidebar`

**کامپوننت پیش‌فرض:** [`Sidebar.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Sidebar.astro)

کامپوننتی که قبل از محتوای صفحه رندر می‌شود و ناوبری سراسری را در خود دارد.
پیاده‌سازی پیش‌فرض در صفحه‌نمایش‌های به‌اندازه کافی عریض به‌شکل نوار کناری و در صفحه‌نمایش‌های کوچک (موبایل) داخل یک منوی کشویی نمایش داده می‌شود.
همچنین [`<MobileMenuFooter />`](#mobilemenufooter) را رندر می‌کند تا آیتم‌های بیشتری داخل منوی موبایل نشان داده شود.

#### `MobileMenuFooter`

**کامپوننت پیش‌فرض:** [`MobileMenuFooter.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/MobileMenuFooter.astro)

کامپوننتی که پایین منوی کشویی موبایل رندر می‌شود.
پیاده‌سازی پیش‌فرض [`<ThemeSelect />`](#themeselect) و [`<LanguageSelect />`](#languageselect) را رندر می‌کند.

---

### نوار کناری صفحه

نوار کناری صفحه در Starlight مسئول نمایش فهرست مطالب زیرعنوان‌های صفحه فعلی است.
در صفحه‌نمایش‌های باریک، این نوار به یک منوی کشویی چسبان (sticky) تبدیل می‌شود.

#### `PageSidebar`

**کامپوننت پیش‌فرض:** [`PageSidebar.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/PageSidebar.astro)

کامپوننتی که قبل از محتوای اصلی صفحه رندر می‌شود تا فهرست مطالب را نمایش دهد.
پیاده‌سازی پیش‌فرض [`<TableOfContents />`](#tableofcontents) و [`<MobileTableOfContents />`](#mobiletableofcontents) را رندر می‌کند.

#### `TableOfContents`

**کامپوننت پیش‌فرض:** [`TableOfContents.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/TableOfContents.astro)

کامپوننتی که فهرست مطالب صفحه فعلی را در صفحه‌نمایش‌های عریض‌تر رندر می‌کند.

#### `MobileTableOfContents`

**کامپوننت پیش‌فرض:** [`MobileTableOfContents.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/MobileTableOfContents.astro)

کامپوننتی که فهرست مطالب صفحه فعلی را در صفحه‌نمایش‌های کوچک (موبایل) رندر می‌کند.

---

### محتوا

این کامپوننت‌ها در ستون اصلی محتوای صفحه رندر می‌شوند.

#### `Banner`

**کامپوننت پیش‌فرض:** [`Banner.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Banner.astro)

کامپوننت بنری که بالای هر صفحه رندر می‌شود.
پیاده‌سازی پیش‌فرض بر اساس مقدار [`banner`](/fa/reference/frontmatter/#banner) در frontmatter صفحه تصمیم می‌گیرد که رندر شود یا نه.

#### `ContentPanel`

**کامپوننت پیش‌فرض:** [`ContentPanel.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/ContentPanel.astro)

کامپوننت چیدمانی که دور بخش‌های ستون محتوای اصلی قرار می‌گیرد.

#### `PageTitle`

**کامپوننت پیش‌فرض:** [`PageTitle.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/PageTitle.astro)

کامپوننتی که عنصر `<h1>` صفحه فعلی را در خود دارد.

پیاده‌سازی‌ها باید مثل پیاده‌سازی پیش‌فرض، `id="_top"` را روی عنصر `<h1>` قرار دهند.

#### `DraftContentNotice`

**کامپوننت پیش‌فرض:** [`DraftContentNotice.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/DraftContentNotice.astro)

پیامی که هنگام توسعه، وقتی صفحه فعلی به‌عنوان پیش‌نویس علامت خورده، به کاربران نمایش داده می‌شود.

#### `FallbackContentNotice`

**کامپوننت پیش‌فرض:** [`FallbackContentNotice.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/FallbackContentNotice.astro)

پیامی که در صفحه‌هایی که ترجمه‌ای برای زبان فعلی ندارند به کاربران نمایش داده می‌شود.
فقط در وب‌سایت‌های چندزبانه استفاده می‌شود.

#### `Hero`

**کامپوننت پیش‌فرض:** [`Hero.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Hero.astro)

کامپوننتی که وقتی [`hero`](/fa/reference/frontmatter/#hero) در frontmatter تنظیم شده باشد، بالای صفحه رندر می‌شود.
پیاده‌سازی پیش‌فرض یک عنوان بزرگ، یک شعار (tagline) و لینک‌های فراخوان را همراه با یک تصویر اختیاری نشان می‌دهد.

#### `MarkdownContent`

**کامپوننت پیش‌فرض:** [`MarkdownContent.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/MarkdownContent.astro)

کامپوننتی که دور محتوای اصلی هر صفحه رندر می‌شود.
پیاده‌سازی پیش‌فرض استایل‌های پایه‌ای را برای محتوای Markdown تنظیم می‌کند.

استایل‌های محتوای Markdown در `@astrojs/starlight/style/markdown.css` هم در دسترس هستند و به کلاس CSS به نام `.sl-markdown-content` محدود شده‌اند.

---

### فوتر

این کامپوننت‌ها پایین ستون اصلی محتوای صفحه رندر می‌شوند.

#### `Footer`

**کامپوننت پیش‌فرض:** [`Footer.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Footer.astro)

کامپوننت فوتر که پایین هر صفحه نمایش داده می‌شود.
پیاده‌سازی پیش‌فرض [`<LastUpdated />`](#lastupdated)، [`<Pagination />`](#pagination) و [`<EditLink />`](#editlink) را نمایش می‌دهد.

#### `LastUpdated`

**کامپوننت پیش‌فرض:** [`LastUpdated.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/LastUpdated.astro)

کامپوننتی که در فوتر صفحه رندر می‌شود تا تاریخ آخرین به‌روزرسانی را نمایش دهد.

#### `EditLink`

**کامپوننت پیش‌فرض:** [`EditLink.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/EditLink.astro)

کامپوننتی که در فوتر صفحه رندر می‌شود تا لینکی به محل ویرایش صفحه نمایش دهد.

#### `Pagination`

**کامپوننت پیش‌فرض:** [`Pagination.astro`](https://github.com/withastro/starlight/blob/main/packages/starlight/src/components/Pagination.astro)

کامپوننتی که در فوتر صفحه رندر می‌شود تا فلش‌های ناوبری بین صفحه قبلی و بعدی را نمایش دهد.
