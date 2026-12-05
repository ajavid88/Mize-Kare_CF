<img src="./docs/logo.svg" width="56" height="56" alt="CFnew">

# CFnew Panel — نسخه دیپلوی روی Render

این نسخه از [cfnew-panel](https://github.com/byJoey/cfnew-panel) برای اجرای مستقیم روی **Render** (سرویس Node بومی) آماده شده است. کنترل‌پنل CFnew، عملیات آدرس‌های بهینه و تولید اشتراک روی Render اجرا می‌شود و Cloudflare Worker فقط ترافیک پراکسی را منتقل و پیکربندی KV را نگه می‌دارد. ترافیک نودها مستقیماً به Worker شما وصل می‌شود، نه از طریق پنل.

> نگاشت: ورودی Vercel (`api/index.mjs` و `src/api/`) حذف شد و به‌جای آن از `src/server.mjs` با `npm start` استفاده می‌شود که روی `0.0.0.0:$PORT` گوش می‌دهد.

## پیش‌نیازها

1. یک Cloudflare Worker با [CFnew هسته-only](https://github.com/byJoey/cfnew/tree/core-only) دیپلوی شده. متغیر `u` در Worker را برابر UUID خودتان قرار دهید. برای ذخیره آنلاین پیکربندی، KV ببندید و نام آن را `C` یا `c` بگذارید. تاریخ سازگاری: `2026-01-20`.
2. یک حساب Render در <https://render.com>.
3. (اختیاری) یک مخزن GitHub برای کد این پنل.

## دیپلوی روی Render

### روش A — با Blueprint (پیشنهادی)

1. کد این پوشه را به یک مخزن GitHub خودتان push کنید (شامل فایل `render.yaml`).
2. در Render وارد داشبورد شوید: **New → Blueprint**.
3. مخزن GitHub خود را انتخاب کنید؛ Render فایل `render.yaml` را می‌خواند و یک Web Service به‌نام `cfnew-panel` می‌سازد.
4. اگر می‌خواهید Worker خاصی را مقید کنید، قبل از اولین دیپلوی در **Environment** سرویس، متغیر `w` را پر کنید؛ در غیر این صورت خالی بماند تا پنل عمومی باشد.
5. روی **Apply** بزنید و منتظر بمانید تا build و deploy تمام شود. Render به‌صورت خودکار `npm install` و سپس `npm start` را اجرا می‌کند و روی پورت تزریق‌شده (`$PORT`) گوش می‌دهد.
6. آدرس اختصاصی Render (مانند `https://cfnew-panel-xxxx.onrender.com`) را باز کنید. در حالت پنل عمومی، فرم ورود با زمینه و UUID نمایش داده می‌شود.

### روش B — بدون Blueprint (دستی)

1. در Render: **New → Web Service**.
2. مخزن GitHub را متصل کنید.
3. تنظیمات:
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Health Check Path**: `/health`
4. در بخش **Environment** متغیرها را اضافه کنید (اختیاری):
   - `w` — خالی برای پنل عمومی، یا `https://your-worker.example.com` برای مقید کردن به یک Worker.
5. **Create Web Service** را بزنید.

## متغیر `w`

| مقدار | رفتار ورودی |
| --- | --- |
| خالی / تنظیم‌نشده | پنل عمومی. صفحه اول فرم ورود با Worker و UUID نمایش می‌دهد. |
| `https://your-worker.example.com` | فقط این Worker مدیریت می‌شود. صفحه اول `hello` برمی‌گرداند؛ کنسول از مسیر `https://آدرس-render/UUID` باز می‌شود. |

فقط ریشه HTTPS ورکر را وارد کنید؛ بدون UUID، مسیر یا کوئری. پیشوند `https://` قابل حذف است. مقدار نامعتبر اتصال را رد می‌کند.

در حالت Worker ثابت:

```text
کنسول:   https://آدرس-render.onrender.com/UUID-شما
اشتراک:  https://آدرس-render.onrender.com/UUID-شما/sub
Clash:   https://آدرس-render.onrender.com/UUID-شما/sub?target=clash
```

## حالت عمومی

روی صفحه اول، Worker و UUID (یا مسیر سفارشی `d`) را وارد کنید. یا مستقیماً با:

```text
کنسول:   /panel?host=your-worker.example.com&uuid=UUID
اشتراک:  /sub?host=your-worker.example.com&uuid=UUID
Clash:   /sub?host=your-worker.example.com&uuid=UUID&target=clash
```

اهداف پشتیبانی‌شده: `base64`, `v2ray`, `clash`, `stash`, `singbox`, `surge`, `loon`, `quanx`. اگر `target` مشخص نشود، از User-Agent کلاینت شناسایی می‌شود.

## اجرای محلی

```bash
npm install
npm start          # روی 0.0.0.0:3100 گوش می‌دهد
# یا با Worker مقید:
w=https://your-worker.example.com npm start
# پورت دلخواه:
PORT=8080 npm start
```

سپس <http://localhost:3100> را باز کنید. با reverse proxy (Nginx/Caddy) و HTTPS پشت آن قرار دهید؛ ورودی مدیریت بدون HTTPS را بیرون قرار ندهید.

## Docker (اختیاری)

```bash
docker compose up -d --build
# متغیر w را در فایل .env یا compose قرار دهید.
```

## ساخت مجدد CSS

فایل `src/theme.css` از پیش ساخته و در repo قرار دارد؛ Render نیازی به build CSS ندارد. فقط اگر `src/styles/theme.tailwind.css` را تغییر دادید، دستور زیر را محلی اجرا و خروجی را commit کنید:

```bash
npm run build:css
```

## تست

```bash
npm ci
npm test
```

تست‌ها از KV در حافظه و یک Worker ایزوله محلی استفاده می‌کنند؛ به Worker واقعی شما دسترسی نمی‌زنند. `CFNEW_ALLOW_PRIVATE=yes` فقط برای تست ایزوله است؛ روی Render تنظیم نکنید.

## رابط

- سه حالت پوسته: سیستم، روشن، تاریک — انتخاب در گوشه بالا، ذخیره در مرورگر.
- نوار بالا لینک‌های مستقیم به اشتراک، وضعیت، پیکربندی پایه، آدرس‌های بهینه و کنترل‌های پیشرفته را دارد.
- هر تغییری نوار ذخیره پایین را فعال می‌کند («تغییرات ذخیره‌نشده»); با Ctrl+S / Cmd+S هم ذخیره می‌شود.
- تایپوگرافی و چیدمان بر اساس Geist (سیستم طراحی Vercel)؛ فونت‌ها و CSS خود پنل سرو می‌شود، بدون CDN.

## محدودیت‌ها و یادداشت‌ها

- ترافیک پراکسی به Worker شما وصل می‌شود؛ پنل فقط پیکربندی، تولید اشتراک و تست بهینه را انجام می‌دهد.
- درخواست تست IP در سرور Render اجرا می‌شود؛ تأخیر از دید سرور است. تست آنلاین IPv6 در پلتفرم‌های ابری گاهی خطای خروجی می‌دهد؛ نتایج تست آنلاین جایگزین speed-test کلاینت نیست.
- sing-box از فرمت DNS/مسیریابی 1.12 به بعد استفاده می‌کند؛ قوانین داخلی در زمان راه‌اندازی دانلود نمی‌شوند. مجوز قوانین: `NOTICE` و مسیر `/rules-license`.
- حداکثر حجم بدنه درخواست ۱ MiB؛ برای آدرس‌های زیاد از URL لیست آنلاین استفاده کنید. سلامت سرویس: `/health`.
- پنل UUID یا پیکربندی را در پایگاه داده نمی‌نویسد. «یادآوری نود» فقط در مرورگر فعلی ذخیره می‌شود. UUID و آدرس اشتراک مانند گواه دسترسی هستند؛ به اشتراک نگذارید.

## منشأ و مجوز

این نسخه بر پایه [cfnew-panel](https://github.com/byJoey/cfnew-panel) اثر byJoey، تحت [مجوز سفارشی CFnew (SOURCE LICENSE)](./LICENSE) تهیه شده است. اجازه استفاده، تغییر و توسعه مجدد با حفظ منشأ داده می‌شود؛ بازنویسی AI باید منشأ را حفظ کند و به‌عنوان اثر کاملاً جدید معرفی نشود. قوانین داخلی تحت GPL-3.0 (مجوز جداگانه در `src/singbox-rules.LICENSE`). فونت‌های Geist از [vercel/geist-font](https://github.com/vercel/geist-font) تحت SIL OFL 1.1.

این پروژه برای مطالعه و تحقیق شبکه ارائه شده؛ مطابق قوانین محلی و شرایط سرویس پلتفرم‌های استفاده‌شده عمل کنید.
# mize-kare_cf
