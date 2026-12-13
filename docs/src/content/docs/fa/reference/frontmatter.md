---
title: مرجع frontmatter
description: مروری بر فیلدهای پیش‌فرض frontmatter که Starlight از آن‌ها پشتیبانی می‌کند.
---

می‌توانید هر صفحهٔ Markdown و MDX را در Starlight جداگانه سفارشی کنید؛ کافی است مقدارهایی را در frontmatter آن تنظیم کنید. برای مثال، یک صفحهٔ معمولی ممکن است فیلدهای `title` و `description` را تنظیم کند:

```md {3-4}
---
# src/content/docs/example.md
title: About this project
description: Learn more about the project I’m working on.
---

Welcome to the about page!
```

## فیلدهای frontmatter

### `title` (الزامی)

**نوع:** `string`

باید برای هر صفحه یک عنوان بدهید. این عنوان در بالای صفحه، در تب‌های مرورگر و در فراداده (metadata) صفحه نمایش داده می‌شود.

### `description`

**نوع:** `string`

توضیح صفحه در فرادادهٔ صفحه استفاده می‌شود و موتورهای جستجو و پیش‌نمایش‌های شبکه‌های اجتماعی از آن استفاده می‌کنند.

### `slug`

**نوع:** `string`

slug صفحه را بازنویسی می‌کند. برای جزئیات بیشتر، بخش [“Defining custom IDs”](https://docs.astro.build/en/guides/content-collections/#defining-custom-ids) را در مستندات Astro ببینید.

### `editUrl`

**نوع:** `string | boolean`

[پیکربندی سراسری `editLink`](/fa/reference/configuration/#editlink) را بازنویسی می‌کند. برای غیرفعال کردن لینک «ویرایش صفحه» در یک صفحهٔ خاص، آن را `false` کنید، یا یک URL دیگر بدهید که محتوای این صفحه در آن قابل ویرایش است.

### `head`

**نوع:** [`HeadConfig[]`](/fa/reference/configuration/#headconfig)

با فیلد `head` در frontmatter می‌توانید تگ‌های بیشتری به `<head>` صفحهٔ خود اضافه کنید. یعنی می‌توانید استایل‌های سفارشی، فراداده یا تگ‌های دیگر را فقط به یک صفحه اضافه کنید. مشابه [گزینهٔ سراسری `head`](/fa/reference/configuration/#head).

```md
---
# src/content/docs/example.md
title: About us
head:
  # Use a custom <title> tag
  - tag: title
    content: Custom about title
---
```

### `tableOfContents`

**نوع:** `false | { minHeadingLevel?: number; maxHeadingLevel?: number; }`

[پیکربندی سراسری `tableOfContents`](/fa/reference/configuration/#tableofcontents) را بازنویسی می‌کند.
سطح‌های سرتیترهایی را که باید در فهرست مطالب بیایند سفارشی کنید، یا برای پنهان کردن فهرست مطالب در این صفحه آن را `false` کنید.

```md
---
# src/content/docs/example.md
title: Page with only H2s in the table of contents
tableOfContents:
  minHeadingLevel: 2
  maxHeadingLevel: 2
---
```

```md
---
# src/content/docs/example.md
title: Page with no table of contents
tableOfContents: false
---
```

### `template`

**نوع:** `'doc' | 'splash'`  
**پیش‌فرض:** `'doc'`

قالب چیدمان (layout) این صفحه را تعیین می‌کند.
صفحه‌ها به‌طور پیش‌فرض از چیدمان `'doc'` استفاده می‌کنند.
برای استفاده از یک چیدمان عریض‌تر بدون نوار کناری که برای صفحه‌های فرود (landing) طراحی شده است، آن را `'splash'` کنید.

### `hero`

**نوع:** [`HeroConfig`](#heroconfig)

یک کامپوننت hero به بالای این صفحه اضافه می‌کند. همراه با `template: splash` خوب کار می‌کند.

برای مثال، این پیکربندی چند گزینهٔ رایج را نشان می‌دهد، از جمله بارگذاری یک تصویر از مخزن شما.

```md
---
# src/content/docs/example.md
title: My Home Page
template: splash
hero:
  title: 'My Project: Stellar Stuff Sooner'
  tagline: Take your stuff to the moon and back in the blink of an eye.
  image:
    alt: A glittering, brightly colored logo
    file: ~/assets/logo.png
  actions:
    - text: Tell me more
      link: /getting-started/
      icon: right-arrow
    - text: View on GitHub
      link: https://github.com/astronaut/my-project
      icon: external
      variant: minimal
      attrs:
        rel: me
---
```

می‌توانید نسخه‌های متفاوتی از تصویر hero را در حالت روشن و تاریک نمایش دهید.

```md
---
# src/content/docs/example.md
hero:
  image:
    alt: A glittering, brightly colored logo
    dark: ~/assets/logo-dark.png
    light: ~/assets/logo-light.png
---
```

#### `HeroConfig`

```ts
interface HeroConfig {
  title?: string;
  tagline?: string;
  image?:
    | {
        // Relative path to an image in your repository.
        file: string;
        // Alt text to make the image accessible to assistive technology
        alt?: string;
      }
    | {
        // Relative path to an image in your repository to be used for dark mode.
        dark: string;
        // Relative path to an image in your repository to be used for light mode.
        light: string;
        // Alt text to make the image accessible to assistive technology
        alt?: string;
      }
    | {
        // Raw HTML to use in the image slot.
        // Could be a custom `<img>` tag or inline `<svg>`.
        html: string;
      };
  actions?: Array<{
    text: string;
    link: string;
    variant?: 'primary' | 'secondary' | 'minimal';
    icon?: string;
    attrs?: Record<string, string | number | boolean>;
  }>;
}
```

### `banner`

**نوع:** `{ content: string }`

یک بنر اطلاع‌رسانی در بالای این صفحه نمایش می‌دهد.

مقدار `content` می‌تواند HTML برای لینک‌ها یا محتوای دیگر داشته باشد.
برای مثال، این صفحه یک بنر با لینکی به `example.com` نمایش می‌دهد.

```md
---
# src/content/docs/example.md
title: Page with a banner
banner:
  content: |
    We just launched something cool!
    <a href="https://example.com">Check it out</a>
---
```

### `lastUpdated`

**نوع:** `Date | boolean`

[گزینهٔ سراسری `lastUpdated`](/fa/reference/configuration/#lastupdated) را بازنویسی می‌کند. اگر تاریخی تعیین شود، باید یک [timestamp معتبر YAML](https://yaml.org/type/timestamp.html) باشد و جای تاریخ ذخیره‌شده در تاریخچهٔ Git برای این صفحه را می‌گیرد.

```md
---
# src/content/docs/example.md
title: Page with a custom last update date
lastUpdated: 2022-08-09
---
```

### `prev`

**نوع:** `boolean | string | { link?: string; label?: string }`

[گزینهٔ سراسری `pagination`](/fa/reference/configuration/#pagination) را بازنویسی می‌کند. اگر یک رشته داده شود، متن لینک ساخته‌شده جایگزین می‌شود و اگر یک شیء داده شود، هم لینک و هم متن بازنویسی می‌شوند.

```md
---
# src/content/docs/example.md
# Hide the previous page link
prev: false
---
```

```md
---
# src/content/docs/example.md
# Override the previous page link text
prev: Continue the tutorial
---
```

```md
---
# src/content/docs/example.md
# Override both the previous page link and text
prev:
  link: /unrelated-page/
  label: Check out this other page
---
```

### `next`

**نوع:** `boolean | string | { link?: string; label?: string }`

مانند [`prev`](#prev) است، اما برای لینک صفحهٔ بعدی.

```md
---
# src/content/docs/example.md
# Hide the next page link
next: false
---
```

### `pagefind`

**نوع:** `boolean`  
**پیش‌فرض:** `true`

تعیین می‌کند که آیا این صفحه در فهرست جستجوی [Pagefind](https://pagefind.app/) قرار بگیرد یا نه. برای حذف یک صفحه از نتیجه‌های جستجو، آن را `false` کنید:

```md
---
# src/content/docs/example.md
# Hide this page from the search index
pagefind: false
---
```

### `draft`

**نوع:** `boolean`  
**پیش‌فرض:** `false`

تعیین می‌کند که آیا این صفحه پیش‌نویس (draft) حساب شود و در [buildهای production](https://docs.astro.build/en/reference/cli-reference/#astro-build) قرار نگیرد. برای علامت زدن یک صفحه به‌عنوان پیش‌نویس و نمایش آن فقط در زمان توسعه، آن را `true` کنید.

```md
---
# src/content/docs/example.md
# Exclude this page from production builds
draft: true
---
```

چون صفحه‌های پیش‌نویس در خروجی build قرار نمی‌گیرند، نمی‌توانید آن‌ها را مستقیماً با [slugها](/fa/guides/sidebar/#internal-links) به پیکربندی نوار کناری وب‌سایت خود اضافه کنید.
صفحه‌های پیش‌نویس در پوشه‌هایی که برای [لینک‌های خودکار نوار کناری](/fa/guides/sidebar/#autogenerated-links) استفاده می‌شوند، در buildهای production به‌طور خودکار کنار گذاشته می‌شوند.

### `sidebar`

**نوع:** [`SidebarConfig`](#sidebarconfig)

تعیین می‌کند که این صفحه هنگام استفاده از یک گروه لینک خودکار، در [نوار کناری](/fa/reference/configuration/#sidebar) چگونه نمایش داده شود.

#### `SidebarConfig`

```ts
interface SidebarConfig {
  label?: string;
  order?: number;
  hidden?: boolean;
  badge?: string | BadgeConfig;
  attrs?: Record<string, string | number | boolean | undefined>;
}
```

#### `label`

**نوع:** `string`  
**پیش‌فرض:** [`title`](#title-الزامی) صفحه

برچسب این صفحه را در نوار کناری، وقتی در یک گروه لینک خودکار نمایش داده می‌شود، تعیین می‌کند.

```md
---
# src/content/docs/example.md
title: About this project
sidebar:
  label: About
---
```

#### `order`

**نوع:** `number`

ترتیب این صفحه را هنگام مرتب‌سازی یک گروه لینک خودکار کنترل می‌کند.
عددهای کوچک‌تر بالاتر در گروه لینک نمایش داده می‌شوند.

```md
---
# src/content/docs/example.md
title: Page to display first
sidebar:
  order: 1
---
```

#### `hidden`

**نوع:** `boolean`  
**پیش‌فرض:** `false`

از قرار گرفتن این صفحه در یک گروه خودکار نوار کناری جلوگیری می‌کند.

```md
---
# src/content/docs/example.md
title: Page to hide from autogenerated sidebar
sidebar:
  hidden: true
---
```

#### `badge`

**نوع:** <code>string | <a href="/fa/reference/configuration/#badgeconfig">BadgeConfig</a></code>

وقتی صفحه در یک گروه لینک خودکار نمایش داده می‌شود، یک نشان (badge) کنار آن در نوار کناری اضافه می‌کند.
اگر یک رشته بدهید، نشان با رنگ تأکیدی پیش‌فرض نمایش داده می‌شود.
در صورت نیاز، برای سفارشی کردن نشان یک [شیء `BadgeConfig`](/fa/reference/configuration/#badgeconfig) با فیلدهای `text`، `variant` و `class` بدهید.

```md
---
# src/content/docs/example.md
title: Page with a badge
sidebar:
  # Uses the default variant matching your site’s accent color
  badge: New
---
```

```md
---
# src/content/docs/example.md
title: Page with a badge
sidebar:
  badge:
    text: Experimental
    variant: caution
---
```

#### `attrs`

**نوع:** `Record<string, string | number | boolean | undefined>`

attributeهای HTML که وقتی صفحه در یک گروه لینک خودکار نمایش داده می‌شود، به لینک آن در نوار کناری اضافه می‌شوند.
اگر [`autogenerate.attrs`](/fa/guides/sidebar/#custom-html-attributes-for-autogenerated-links) روی گروه خودکاری که این صفحه در آن است تنظیم شده باشد، attributeهای frontmatter با attributeهای گروه ترکیب می‌شوند.

```md
---
# src/content/docs/example.md
title: Page opening in a new tab
sidebar:
  # Opens the page in a new tab
  attrs:
    target: _blank
---
```

## سفارشی‌سازی schema فیلدهای frontmatter

schema فیلدهای frontmatter برای مجموعهٔ محتوای `docs` در Starlight، در فایل `src/content.config.ts` و با تابع کمکی `docsSchema()` پیکربندی می‌شود:

```ts {4,7}
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { docsLoader, i18nLoader } from '@astrojs/starlight/loaders';
import { docsSchema } from '@astrojs/starlight/schema';

export const collections = {
  docs: defineCollection({ loader: docsLoader(), schema: docsSchema() }),
};
```

دربارهٔ schema مجموعه‌های محتوا در بخش [“Defining a collection schema”](https://docs.astro.build/en/guides/content-collections/#defining-the-collection-schema) در مستندات Astro بیشتر بخوانید.

`docsSchema()` گزینه‌های زیر را می‌پذیرد:

### `extend`

**نوع:** یک schema از Zod یا تابعی که یک schema از Zod برمی‌گرداند  
**پیش‌فرض:** `z.object({})`

با تنظیم `extend` در گزینه‌های `docsSchema()`، فیلدهای بیشتری به schema در Starlight اضافه کنید.
مقدار آن باید یک [schema از Zod](https://docs.astro.build/en/guides/content-collections/#defining-datatypes-with-zod) باشد.

در مثال زیر، برای `description` نوع سخت‌گیرانه‌تری می‌دهیم تا الزامی شود و یک فیلد اختیاری جدید به نام `category` اضافه می‌کنیم:

```ts {11-16}
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { z } from 'astro/zod';
import { docsLoader } from '@astrojs/starlight/loaders';
import { docsSchema } from '@astrojs/starlight/schema';

export const collections = {
  docs: defineCollection({
    loader: docsLoader(),
    schema: docsSchema({
      extend: z.object({
        // Make a built-in field required instead of optional.
        description: z.string(),
        // Add a new field to the schema.
        category: z.enum(['tutorial', 'guide', 'reference']).optional(),
      }),
    }),
  }),
};
```

برای استفاده از [تابع کمکی `image()` در Astro](https://docs.astro.build/en/guides/images/#images-in-content-collections)، از تابعی استفاده کنید که افزونهٔ schema شما را برمی‌گرداند:

```ts {11-16}
// src/content.config.ts
import { defineCollection } from 'astro:content';
import { z } from 'astro/zod';
import { docsLoader } from '@astrojs/starlight/loaders';
import { docsSchema } from '@astrojs/starlight/schema';

export const collections = {
  docs: defineCollection({
    loader: docsLoader(),
    schema: docsSchema({
      extend: ({ image }) => {
        return z.object({
          // Add a field that must resolve to a local image.
          cover: image(),
        });
      },
    }),
  }),
};
```
