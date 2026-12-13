---
title: مرجع پلاگین‌ها
description: مروری بر API پلاگین‌های Starlight.
tableOfContents:
  maxHeadingLevel: 4
---

پلاگین‌های Starlight می‌توانند پیکربندی، رابط کاربری و رفتار Starlight را سفارشی کنند و در عین حال به‌راحتی قابل اشتراک‌گذاری و استفادهٔ دوباره هستند.
این صفحهٔ مرجع، API‌ای را که پلاگین‌ها به آن دسترسی دارند توضیح می‌دهد.

دربارهٔ استفاده از یک پلاگین Starlight در [مرجع پیکربندی](/fa/reference/configuration/#plugins) بیشتر بخوانید یا برای دیدن فهرست پلاگین‌های موجود به [ویترین پلاگین‌ها](/fa/resources/plugins/#plugins) سر بزنید.

## مرجع سریع API

یک پلاگین Starlight شکل زیر را دارد.
برای جزئیات ویژگی‌ها و پارامترهای مختلف hookها، بخش‌های پایین را ببینید.

<!-- prettier-ignore-start -->
```ts
interface StarlightPlugin {
  name: string;
  hooks: {
    'i18n:setup'?: (options: {
      injectTranslations: (
        translations: Record<string, Record<string, string>>
      ) => void;
    }) => void | Promise<void>;
    'config:setup': (options: {
      config: StarlightUserConfig;
      updateConfig: (newConfig: StarlightUserConfig) => void;
      addIntegration: (integration: AstroIntegration) => void;
      addRouteMiddleware: (config: { entrypoint: string; order?: 'pre' | 'post' | 'default' }) => void;
      astroConfig: AstroConfig;
      command: 'dev' | 'build' | 'preview';
      isRestart: boolean;
      logger: AstroIntegrationLogger;
      useTranslations: (lang: string) => I18nT;
      absolutePathToLang: (path: string) => string;
    }) => void | Promise<void>;
  };
}
```
<!-- prettier-ignore-end -->

## `name`

**نوع:** `string`

هر پلاگین باید یک نام یکتا داشته باشد که آن را توصیف کند. این نام هنگام [ثبت پیام‌های لاگ](#logger) مربوط به این پلاگین استفاده می‌شود و ممکن است پلاگین‌های دیگر از آن برای تشخیص وجود این پلاگین استفاده کنند.

## `hooks`

hookها توابعی هستند که Starlight آن‌ها را صدا می‌زند تا کد پلاگین را در زمان‌های مشخصی اجرا کند.

برای گرفتن نوع آرگومان‌های یک hook، از نوع کمکی `HookParameters` استفاده کنید و نام hook را به آن بدهید.
در مثال زیر، نوع پارامتر `options` با آرگومان‌هایی که به hook `config:setup` داده می‌شوند مطابقت دارد:

```ts
import type { HookParameters } from '@astrojs/starlight/types';

function configSetup(options: HookParameters['config:setup']) {
  options.useTranslations('en');
}
```

### `i18n:setup`

تابع راه‌اندازی چندزبانگی پلاگین که هنگام شروع به کار Starlight صدا زده می‌شود.
از hook `i18n:setup` می‌توان برای افزودن رشته‌های ترجمه استفاده کرد تا پلاگین بتواند از زبان‌های مختلف پشتیبانی کند.
این ترجمه‌ها در hook `config:setup` از طریق [`useTranslations()`](#usetranslations) و در کامپوننت‌های رابط کاربری از طریق [`Astro.locals.t()`](/fa/guides/i18n/#using-ui-translations) در دسترس خواهند بود.

hook `i18n:setup` با گزینه‌های زیر صدا زده می‌شود:

#### `injectTranslations`

**نوع:** `(translations: Record<string, Record<string, string>>) => void`

یک تابع callback برای افزودن یا به‌روزرسانی رشته‌های ترجمه‌ای که در [APIهای بومی‌سازی](/fa/guides/i18n/#using-ui-translations) Starlight استفاده می‌شوند.

در مثال زیر، یک پلاگین برای یک رشتهٔ سفارشی رابط کاربری به نام `myPlugin.doThing` ترجمه‌هایی برای زبان‌های `en` و `fr` اضافه می‌کند:

```ts {6-13} /(injectTranslations)[^(]/
// plugin.ts
export default {
  name: 'plugin-with-translations',
  hooks: {
    'i18n:setup'({ injectTranslations }) {
      injectTranslations({
        en: {
          'myPlugin.doThing': 'Do the thing',
        },
        fr: {
          'myPlugin.doThing': 'Faire le truc',
        },
      });
    },
  },
};
```

برای استفاده از ترجمه‌های اضافه‌شده در رابط کاربری پلاگین خود، [راهنمای «استفاده از ترجمه‌های رابط کاربری»](/fa/guides/i18n/#using-ui-translations) را دنبال کنید.
اگر لازم است رشته‌های رابط کاربری را در hook [`config:setup`](#configsetup) پلاگین خود استفاده کنید، می‌توانید از callback [`useTranslations()`](#usetranslations) کمک بگیرید.

نوع‌های رشته‌های ترجمهٔ یک پلاگین به‌طور خودکار در پروژهٔ کاربر ساخته می‌شوند، اما هنگام کار روی کد خود پلاگین هنوز در دسترس نیستند.
برای تعیین نوع شیء `locals.t` در پلاگین خود، namespaceهای سراسری زیر را در یک فایل تعریف TypeScript اعلام کنید:

```ts
// env.d.ts
declare namespace App {
  type StarlightLocals = import('@astrojs/starlight').StarlightLocals;
  // Define the `locals.t` object in the context of a plugin.
  interface Locals extends StarlightLocals {}
}

declare namespace StarlightApp {
  // Define the additional plugin translations in the `I18n` interface.
  interface I18n {
    'myPlugin.doThing': string;
  }
}
```

اگر شیئی دارید که ترجمه‌های شما را در خود دارد، می‌توانید نوع‌های interface `StarlightApp.I18n` را از یک فایل منبع استنتاج کنید.

برای مثال، با فایل منبع زیر:

```ts title="ui-strings.ts"
export const UIStrings = {
  en: { 'myPlugin.doThing': 'Do the thing' },
  fr: { 'myPlugin.doThing': 'Faire le truc' },
};
```

تعریف زیر نوع‌ها را از کلیدهای انگلیسی در فایل منبع استنتاج می‌کند:

```ts title="env.d.ts"
declare namespace StarlightApp {
  type UIStrings = typeof import('./ui-strings').UIStrings.en;
  interface I18n extends UIStrings {}
}
```

### `config:setup`

تابع راه‌اندازی پیکربندی پلاگین که هنگام شروع به کار Starlight صدا زده می‌شود (در طول hook integration [`astro:config:setup`](https://docs.astro.build/en/reference/integrations-reference/#astroconfigsetup)).
از hook `config:setup` می‌توان برای به‌روزرسانی پیکربندی Starlight یا افزودن integrationهای Astro استفاده کرد.

این hook با گزینه‌های زیر صدا زده می‌شود:

#### `config`

**نوع:** `StarlightUserConfig`

یک نسخهٔ فقط‌خواندنی از [پیکربندی Starlight](/fa/reference/configuration/) که کاربر داده است.
ممکن است این پیکربندی توسط پلاگین‌هایی که پیش از پلاگین فعلی پیکربندی شده‌اند به‌روزرسانی شده باشد.

#### `updateConfig`

**نوع:** `(newConfig: StarlightUserConfig) => void`

یک تابع callback برای به‌روزرسانی [پیکربندی Starlight](/fa/reference/configuration/) که کاربر داده است.
کلیدهای سطح اول پیکربندی را که می‌خواهید بازنویسی کنید بدهید.
برای به‌روزرسانی مقدارهای تودرتو، باید کل شیء تودرتو را بدهید.

برای گسترش یک گزینهٔ پیکربندی موجود بدون بازنویسی آن، مقدار موجود را با spread در مقدار جدید خود قرار دهید.
در مثال زیر، یک حساب شبکهٔ اجتماعی جدید ([`social`](/fa/reference/configuration/#social)) با spread کردن `config.social` در آرایهٔ جدید `social` به پیکربندی موجود اضافه می‌شود:

```ts {6-15}
// plugin.ts
export default {
  name: 'add-twitter-plugin',
  hooks: {
    'config:setup'({ config, updateConfig }) {
      updateConfig({
        social: [
          ...(config.social ?? []),
          {
            icon: 'twitter',
            label: 'Twitter',
            href: 'https://twitter.com/astrodotbuild',
          },
        ],
      });
    },
  },
};
```

#### `addIntegration`

**نوع:** `(integration: AstroIntegration) => void`

یک تابع callback برای افزودن یک [integration برای Astro](https://docs.astro.build/en/reference/integrations-reference/) که پلاگین به آن نیاز دارد.

در مثال زیر، پلاگین ابتدا بررسی می‌کند که آیا [integration ری‌اکت Astro](https://docs.astro.build/en/guides/integrations-guide/react/) پیکربندی شده است یا نه، و اگر نشده باشد، با `addIntegration()` آن را اضافه می‌کند:

```ts {14} "addIntegration,"
// plugin.ts
import react from '@astrojs/react';

export default {
  name: 'plugin-using-react',
  hooks: {
    'config:setup'({ addIntegration, astroConfig }) {
      const isReactLoaded = astroConfig.integrations.find(
        ({ name }) => name === '@astrojs/react'
      );

      // Only add the React integration if it's not already loaded.
      if (!isReactLoaded) {
        addIntegration(react());
      }
    },
  },
};
```

#### `addRouteMiddleware`

**نوع:** `(config: { entrypoint: string; order?: 'pre' | 'post' | 'default' }) => void`

یک تابع callback برای افزودن یک [handler برای middleware مسیر](/fa/guides/route-data/) به وب‌سایت.

ویژگی `entrypoint` باید آدرس ماژول (module specifier) فایل middleware پلاگین شما باشد که یک handler به نام `onRequest` را export می‌کند.

در مثال زیر، پلاگینی که با نام `@example/starlight-plugin` منتشر شده است، با استفاده از یک آدرس ماژول npm یک middleware مسیر اضافه می‌کند:

```js {6-9}
// plugin.ts
export default {
  name: '@example/starlight-plugin',
  hooks: {
    'config:setup'({ addRouteMiddleware }) {
      addRouteMiddleware({
        entrypoint: '@example/starlight-plugin/route-middleware',
      });
    },
  },
};
```

##### کنترل ترتیب اجرا

به‌طور پیش‌فرض، middleware پلاگین‌ها به همان ترتیبی اجرا می‌شود که پلاگین‌ها اضافه شده‌اند.

اگر به کنترل بیشتری روی زمان اجرای middleware خود نیاز دارید، از ویژگی اختیاری `order` استفاده کنید.
برای اجرا پیش از middleware کاربر، `order: "pre"` را تنظیم کنید.
برای اجرا بعد از همهٔ middlewareهای دیگر، `order: "post"` را تنظیم کنید.

اگر دو پلاگین middlewareهایی با مقدار `order` یکسان اضافه کنند، پلاگینی که زودتر اضافه شده است زودتر اجرا می‌شود.

#### `astroConfig`

**نوع:** `AstroConfig`

یک نسخهٔ فقط‌خواندنی از [پیکربندی Astro](https://docs.astro.build/en/reference/configuration-reference/) که کاربر داده است.

#### `command`

**نوع:** `'dev' | 'build' | 'preview'`

دستوری که برای اجرای Starlight استفاده شده است:

- `dev` — پروژه با `astro dev` اجرا شده است
- `build` — پروژه با `astro build` اجرا شده است
- `preview` — پروژه با `astro preview` اجرا شده است

#### `isRestart`

**نوع:** `boolean`

هنگام شروع سرور توسعه `false` و هنگام بارگذاری دوباره `true` است.
یکی از دلیل‌های رایج برای راه‌اندازی دوباره این است که کاربر فایل `astro.config.mjs` را در حالی که سرور توسعه در حال اجراست ویرایش کند.

#### `logger`

**نوع:** `AstroIntegrationLogger`

یک نمونه از [logger مربوط به integrationهای Astro](https://docs.astro.build/en/reference/integrations-reference/#astrointegrationlogger) که می‌توانید با آن لاگ بنویسید.
نام پلاگین به ابتدای همهٔ پیام‌های لاگ اضافه می‌شود.

```ts {6}
// plugin.ts
export default {
  name: 'long-process-plugin',
  hooks: {
    'config:setup'({ logger }) {
      logger.info('Starting long process…');
      // Some long process…
    },
  },
};
```

مثال بالا پیامی را لاگ می‌کند که پیام info داده‌شده را در خود دارد:

```shell
[long-process-plugin] Starting long process…
```

#### `useTranslations`

**نوع:** `(lang: string) => I18nT`

`useTranslations()` را با یک تگ زبان BCP-47 صدا بزنید تا یک تابع کمکی بسازد که به رشته‌های رابط کاربری آن زبان دسترسی می‌دهد.
`useTranslations()` معادلی از API `Astro.locals.t()` را برمی‌گرداند که در کامپوننت‌های Astro در دسترس است.
برای آشنایی بیشتر با APIهای موجود، راهنمای [«استفاده از ترجمه‌های رابط کاربری»](/fa/guides/i18n/#using-ui-translations) را ببینید.

```ts {6}
// plugin.ts
export default {
  name: 'plugin-use-translations',
  hooks: {
    'config:setup'({ useTranslations, logger }) {
      const t = useTranslations('zh-CN');
      logger.info(t('builtWithStarlight.label'));
    },
  },
};
```

مثال بالا پیامی را لاگ می‌کند که یک رشتهٔ داخلی رابط کاربری را برای زبان چینی ساده‌شده در خود دارد:

```shell
[plugin-use-translations] 基于 Starlight 构建
```

#### `absolutePathToLang`

**نوع:** `(path: string) => string`

`absolutePathToLang()` را با مسیر مطلق یک فایل صدا بزنید تا زبان آن فایل را بگیرید.

این کار مخصوصاً هنگام افزودن [پلاگین‌های remark یا rehype](https://docs.astro.build/en/guides/markdown-content/#markdown-processor-plugins) برای پردازش فایل‌های Markdown یا MDX مفید است.
[قالب فایل مجازی](https://github.com/vfile/vfile) که این پلاگین‌ها استفاده می‌کنند، [مسیر مطلق](https://github.com/vfile/vfile#filepath) فایلِ در حال پردازش را در خود دارد که می‌توان آن را با `absolutePathToLang()` برای تشخیص زبان فایل استفاده کرد.
زبان برگشتی را می‌توان با تابع کمکی [`useTranslations()`](#usetranslations) برای گرفتن رشته‌های رابط کاربری آن زبان استفاده کرد.

برای مثال، با پیکربندی Starlight زیر:

```js
starlight({
  title: 'My Docs',
  defaultLocale: 'en',
  locales: {
    // English docs in `src/content/docs/en/`
    en: { label: 'English' },
    // French docs in `src/content/docs/fr/`
    fr: { label: 'Français', lang: 'fr' },
  },
});
```

یک پلاگین می‌تواند زبان یک فایل را با استفاده از مسیر مطلق آن تشخیص دهد:

```ts {6-8} /fr/
// plugin.ts
export default {
  name: 'plugin-use-translations',
  hooks: {
    'config:setup'({ absolutePathToLang, useTranslations, logger }) {
      const lang = absolutePathToLang(
        '/absolute/path/to/project/src/content/docs/fr/index.mdx'
      );
      const t = useTranslations(lang);
      logger.info(t('aside.tip'));
    },
  },
};
```

مثال بالا پیامی را لاگ می‌کند که یک رشتهٔ داخلی رابط کاربری را برای زبان فرانسوی در خود دارد:

```shell
[plugin-use-translations] Astuce
```
