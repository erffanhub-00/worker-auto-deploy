![Worker Auto-Deploy](assets/banner-jellykit.svg)

# worker-auto-deploy

> [English](README.md)

یه جریان دیپلوی مشترک برای همه ورکرهای کلودفلر. پوش کد به `main` ← ورکر خودش
دیپلوی می‌شه. پوشی که فقط مستندات رو عوض کنه هیچ دیپلویی نداره. اضافه کردن یه
ریپوی تازه فقط یه اجرای ورک‌فلوئه — بدون نصب چیزی، بدون `wrangler deploy` دستی.

## چطور کار می‌کنه

- **`deploy-worker.yml`** (ورک‌فلوی مشترک) — همون یه جریان دیپلوی برای همه: یه جاب
  گیت (چک‌اوت ← Node 24 ← ‏`npm ci` ← تست/تایپ‌چک، بدون هیچ Secret کلودفلری تو
  محیطش) ← یه جاب دیپلوی (`wrangler d1 migrations apply` ← ‏`wrangler deploy` ←
  یه اسمک‌چک نرم که آدرس زنده و کد HTTP رو تو لاگ چاپ می‌کنه). هر ریپو هر بار فقط
  یه دیپلوی. ‏callerها این ورک‌فلو رو به یه SHA کامل کامیت پین می‌کنن و فقط همون
  دو تا Secret نام‌برده کلودفلر رو می‌دن — نه `@main`، نه `secrets: inherit` —
  پس تغییر این‌جا فقط وقتی به یه ریپو می‌رسه که SHA پین‌شده‌ش عمداً آپدیت بشه.
- **`setup.yml`** (ورک‌فلوی راه‌اندازی) — برای هر ریپو یه بار اجراش می‌کنی. اول چک
  می‌کنه مقصد واقعاً ورکر wrangler باشه (`wrangler.toml` هست) و اسکریپت npm گیت تو
  `package.json` اون ریپو وجود داشته باشه؛ اگه نه، با خطای واضح رد می‌کنه. بعد فایل
  کوچیک caller (یعنی `.github/workflows/deploy.yml`، حدود ۱۰ خط) رو تو ریپوی مقصد
  می‌نویسه، دو تا Secret کلودفلر رو می‌ذاره، و صبر می‌کنه تا اولین Deploy سبز بشه.
- **`template/deploy.yml`** — همون فایل caller، برای وقتی که بخوای دستی اضافه کنی.

بعد از راه‌اندازی، هر پوش کد به `main` اون ریپو خودش دیپلوی می‌شه. پوشی که
فقط مستندات (مثل README) رو عوض کنه اصلاً دیپلوی راه نمی‌ندازه.

## به چی دست نمی‌زنه

- **فقط ریپوهایی که خودت وصل می‌کنی.** ‏Setup فقط به همون یه ریپویی دست می‌زنه که
  اسمش رو وارد کردی. ریپویی که فایل caller رو نداره نه دیپلوی می‌شه، نه عوض می‌شه،
  نه Secret می‌گیره.
- **فقط تغییر کد دیپلوی می‌شه.** ‏caller فقط با تغییر `src/**`، ‏`wrangler.toml`،
  فایل‌های package و `migrations/` / `public/` / `tests/` (اگه ریپو داشته باشه)
  اجرا می‌شه. پوشی که فقط README رو عوض کرده باشه هیچی رو راه نمی‌ندازه — نه تست،
  نه مایگریشن، نه دیپلوی.

## راه‌اندازی یک‌باره (۳ تا Secret تو همین ریپو)

ریپو رو فورک کن (یا همین‌طور استفاده کن)، بعد این‌ها رو بذار تو
**Settings ← Secrets and variables ← Actions ← New repository secret**:

| Secret | چیه | از کجا بیارمش |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | توکن API برای دیپلوی | داشبورد کلودفلر ← My Profile ← API Tokens ← Create Custom Token. دسترسی‌ها: **Account · Workers Scripts · Edit** و **Account · D1 · Edit**. ‏Account Resources: اکانت خودت. مقدارش رو همون لحظه کپی کن — فقط یه بار نشون داده می‌شه. |
| `CLOUDFLARE_ACCOUNT_ID` | آیدی اکانتت | سایدبار داشبورد کلودفلر، یا `npx wrangler whoami`. |
| `SETUP_GITHUB_TOKEN` | **توکن fine-grained گیت‌هاب**، فقط ریپوهای انتخاب‌شده، کمترین دسترسی، با تاریخ انقضا | بخش «توکن گیت‌هاب» پایین رو ببین. این توکن فایل caller و Secretها رو تو ریپوهایی که انتخاب کردی می‌نویسه. |

### توکن گیت‌هاب (`SETUP_GITHUB_TOKEN`)

از **توکن fine-grained** استفاده کن، نه توکن کلاسیک:

1. گیت‌هاب ← Settings ← Developer settings ← Personal access tokens ←
   **Fine-grained tokens** ← Generate new token.
2. **Resource owner**: اکانت یا سازمانی که صاحب ریپوهای ورکره.
3. **Repository access**: گزینه **Only select repositories** — فقط ریپوهای ورکری
   رو انتخاب کن که می‌خوای وصل کنی. قبل از اجرای setup برای یه ریپو، اون ریپو رو
   به توکن اضافه کن؛ ریپویی که انتخاب نشده باشه دست‌نخورده می‌مونه.
4. **Repository permissions** (کمترین دسترسی، نه بیشتر):
   **Contents: Read and write** (پوش فایل caller)،
   **Workflows: Read and write** (فایل caller تو `.github/workflows`ه)،
   **Secrets: Read and write** (گذاشتن دو تا Secret کلودفلر)،
   **Actions: Read** (صبر کردن برای اولین اجرای Deploy).
   ‏Metadata: Read رو خود گیت‌هاب خودکار اضافه می‌کنه.
5. **Expiration**: کوتاه‌ترین انقضای عملی رو بذار (۳۰ تا ۹۰ روز) — هیچ‌وقت
   «No expiration» نذار. قبل از منقضی شدن بچرخونش: توکن تازه بساز، Secret
   ‏`SETUP_GITHUB_TOKEN` رو آپدیت کن، بعد توکن قدیمی رو revoke کن. موقع ساختنش
   یه یادآوری تو تقویمت بذار.

راه جایگزین کلاسیک، **فقط** اگه توکن fine-grained برای اکانت/سازمانت نمی‌تونه
Secret یا workflow بنویسه (مثلاً سیاست سازمان جلوش رو گرفته): دسترسی‌های
**`repo` + `workflow`**، باز هم **با تاریخ انقضا** و همون چرخش. توکن کلاسیک به
همه ریپوهایی که بهشون دسترسی داری می‌رسه، پس قطعاً بدتره — به محض این‌که دیگه
لازمش نداری revokeش کن.

## اضافه کردن یه ریپو (حدود ۱ دقیقه)

1. تب **Actions** همین ریپو ← **Setup auto-deploy for a repo** ← **Run workflow**.
2. پر کن:
   - `repo` — مثلاً `erffanhub-00/my-worker`
   - `gate` — مثلاً `npm test` یا `npm run typecheck && npm test`
     (فقط بخش‌های `npm test` / `npm run <script>` با `&&`؛ خالی = بدون گیت)
   - `d1-database` — مثلاً `my-database` (خالی = بدون D1)
3. اجراش کن و صبر کن. فایل caller رو پوش می‌کنه، Secretها رو می‌ذاره، و منتظر اولین
   Deploy می‌مونه. سبز که شد یعنی ریپو روی دیپلوی خودکاره.

از اون به بعد: پوش کد به `main` ← Deploy اجرا می‌شه ← ورکر آپدیت می‌شه روی
`https://<worker-name>.<your-subdomain>.workers.dev`. پوش‌های فقط‌مستندات با
فیلتر مسیر caller نادیده گرفته می‌شن.

## ریپو چی لازم داره

- ورکر wrangler باشه (`wrangler.toml` تو روت ریپو).
- `package.json` **و `package-lock.json`** تو روت ریپو باشن (دیپلوی `npm ci` اجرا می‌کنه).
- `package.json` اسکریپت گیت رو داشته باشه (اگه گیت تعیین کردی).
- برنچ پیش‌فرض `main` باشه.
- مایگریشن‌های D1 تو پوشه `migrations/` باشن (اگه `d1-database` تعیین کردی).

## راه دستی (بدون ورک‌فلوی setup)

1. `template/deploy.yml` رو کپی کن به `.github/workflows/deploy.yml` تو ریپو و
   `gate` / `d1-database` رو تنظیم کن (خط‌هایی که لازم نداری رو پاک کن).
2. `CLOUDFLARE_API_TOKEN` و `CLOUDFLARE_ACCOUNT_ID` رو تو Secrets همون ریپو بذار.
3. یه تغییر کد به `main` پوش کن (پوش فقط‌مستندات دیپلوی نمی‌شه).

## اگه Deploy قرمز شد

روی اجرای قرمز تو تب Actions ریپو کلیک کن — قدم خراب دلیلش رو می‌گه:

- **Gate** — تست/تایپ‌چک خرابه. کد رو درست کن و دوباره پوش کن.
- **Apply D1 migrations** — اسم دیتابیس تو `d1-database` اشتباهه، یا مایگریشن نیست.
- **Deploy worker** — معمولاً مشکل توکن یا Secretهاست؛ دو تا Secret کلودفلر و
  دسترسی‌های توکن رو دوباره چک کن.
- **Setup موقع کلون/پوش افتاد** — ریپوی مقصد روی توکن fine-grained انتخاب نشده،
  توکن دسترسی‌های Contents/Workflows/Secrets از نوع read-write یا Actions از نوع
  read رو نداره، منقضی
  شده، یا `repo` رو به شکل `owner/name` وارد نکردی.

## نکته‌های امنیتی

- توکن کلودفلر فقط دو تا دسترسی داره (Workers Scripts Edit و D1 Edit) و فقط برای یه
  اکانته. به چیز دیگه‌ای دست نمی‌زنه.
- توکن گیت‌هاب فقط به ریپوهای ورکر انتخاب‌شده محدوده، فقط دسترسی‌های Contents و
  Workflows و Secrets از نوع read/write و Actions از نوع read رو داره، و منقضی می‌شه. فقط به شکل Secret
  تو همین ریپو می‌مونه — هیچ‌وقت تو فایل ورک‌فلو یا چت نذارش. قبل از انقضا
  بچرخونش و اگه لو رفت فوراً revokeش کن.
- ‏callerها ورک‌فلوی مشترک رو به یه SHA کامل کامیت پین می‌کنن و فقط همون دو تا
  Secret نام‌برده کلودفلر رو می‌دن. جاب گیت که تست‌هات رو اجرا می‌کنه هیچ Secret
  کلودفلری نداره؛ فقط جاب دیپلوی بعد از اون داره. همه ورک‌فلوها با دسترسی فقط‌خواندنی
  ‏`GITHUB_TOKEN` اجرا می‌شن (`contents: read`).
- هر ریپو کپی خودش از دو تا Secret کلودفلر رو داره، پس حذف یه ریپو از سیستم یعنی
  فقط پاک کردن فایل caller و Secretهاش.

## لایسنس

MIT — فایل [LICENSE](LICENSE) را ببینید.

---

## Me
[![Telegram](https://img.shields.io/badge/Telegram-erffan__hub-blue?style=for-the-badge&logo=telegram)](https://t.me/erffan_hub)
[![Twitter](https://img.shields.io/badge/Twitter-@Erffanhub__00-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Erffanhub_00)
[![Gist](https://img.shields.io/badge/Gist-Profile-000000?style=for-the-badge&logo=github)](https://gist.github.com/erffanhub-00)
[![Github](https://img.shields.io/badge/Github-Profile-000000?style=for-the-badge&logo=github)](https://github.com/erffanhub-00)
