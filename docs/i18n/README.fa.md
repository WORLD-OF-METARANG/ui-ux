<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div dir="rtl" lang="fa-IR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="fa-IR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**زبان‌های رسمی (۷/۷):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **نقش معماری (`ui-ux-design-systems` · `REPO-018`):** سیستم دیزاین رسمی، رجیستری توکن‌های W3C DTCG (با خط مبنای مرجع **حالت تاریک Dark Mode + راست‌به‌چپ فارسی `fa-IR`**)، آرشیو مشخصات HUD سه‌بعدی/VR و مرکز حاکمیت DesignOps برای تمامی ۶ فرانت‌اند وب و کلاینت‌های سه‌بعدی **متاورس رنگ (متارنگ)** (`WORLD-OF-METARANG`).
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

مرجع رسمی و متن‌باز **معماری UI/UX، رجیستری توکن‌های طراحی W3C و قطب مشخصات DesignOps** (`GNU AGPL-3.0-only`) برای جهان موازی سه‌بعدی ۴۰ مخزنی **متاورس رنگ (متارنگ)**. استاندارد مرجع مهندسی بصری متارنگ **حالت تاریک (`#090D16`، فایل `colors-dark.json` با `base_standard: true`) + راست‌به‌چپ فارسی (`fa-IR` با فونت `Vazirmatn`/`IRANSansX`)** را به‌عنوان خط مبنای اصلی قفل می‌کند و سپس تم‌دهی و بومی‌سازی تمیز به **حالت روشن (`#F8FAFC`)**، **عربی راست‌به‌چپ (`ar-SA`)** و **زبان‌های بین‌المللی چپ‌به‌راست (`en-US`، `ru-RU`، `zh-CN`، `tr-TR`، `ja-JP`)** را در بسترهای وب (`metarang.com`، `world.metarang.com`)، موبایل، Unity WebGL و هدست VR پوشش می‌دهد.

---

## ۱. نقش معماری و جدول طبقه‌بندی حاکمیتی چهاربعدی (4D Taxonomy)

مخزن `WORLD-OF-METARANG/ui-ux` (`REPO-018`) توکن‌های بصری (`00-design-system/tokens/`)، فرم‌های ساختاریافته YAML ثبت تسک طراحی (`.github/ISSUE_TEMPLATE/`)، پیوند فایل‌های مرکزی Figma و سلسله‌مراتب نسخه‌بندی‌شده دارایی‌ها (`01-external-index/`، `02-internal-index/`، `03-3d-environments/`، `04-community-concepts/`، `05-contributors/`) را برای `web-nextjs`، `app-reactjs`، `sso-web`، `admin-panel`، `shop-3d-web`، `faqhub-web` و `world-3d-client` تعریف می‌کند. تمام ارقام زیر بر مبنای کامیت پایه `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`AUDIT-v2026.12.19-R3`) راستی‌آزمایی شده‌اند.

| بُعد حاکمیتی | مقدار راستی‌آزمایی‌شده | منبع شواهد |
| :--- | :--- | :--- |
| **شناسه و اسلاگ مخزن** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **مجوز و مالکیت** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **شاخه علمی** | `ui-ux-design-systems` (`stage4-ui-i18n`، موج `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **صفحه اجرا** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | ممیزی دایرکتوری و توکن‌ها |
| **سطح بحرانیت و آمادگی** | `Tier-2-Core-Domain` · **`88%`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **هش کامیت پایه** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **ابعاد مخزن** | `218` فایل ثبت‌شده (`107` PNG + `12` JPG = `13.07 MB`، `53` MD، `27` `.gitkeep`، `6` YML، `5` JSON، `0` `.pyc`) · `358` خط توکن/پیکربندی/ورک‌فلو | اسکن قطعی Git |
| **نمادها و آزمون‌ها** | **`11`** نماد توکن/فرم/ورک‌فلو · **`0`** آزمون خودکار / `0` اسکریپت ساخت توکن npm (در `MR-UI-02` و `MR-UI-03` برنامه‌ریزی‌شده) | `ui-ux.symbols.json` |
| **همتایان قفل اتمی** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | ممیزی مصرف‌کنندگان بین‌مخزنی |

---

## ۲. معماری بین‌مخزنی و نمودارهای جریان DesignOps

### ۲.۱ معماری توکن‌های طراحی و مصرف فرانت‌اندها در چند بستر

```mermaid
flowchart LR
    FIGMA["فایل‌های رسمی مرکزی Figma<br/>ایندکس خارجی · ایندکس داخلی · سه‌بعدی/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json (خط مبنای اصلی)<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>۷ زبان · پیش‌فرض فارسی RTL"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL دسکتاپ/موبایل · VR → world-3d-client"]
    TOK --> APPS["پورتال‌های وب اکوسیستم<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### ۲.۲ چرخه حیات ایشومحور DesignOps و جریان خط مبنای تم

```mermaid
sequenceDiagram
    autonumber
    participant Designer as طراح UI/UX / معمار
    participant Issue as فرم‌های ایشو گیت‌هاب (ui-task.yml)
    participant Ops as اتوماسیون DesignOps (MR-UI-01)
    participant Tokens as 00-design-system/tokens (مبنای Dark+RTL)
    participant CI as ci-actions@v2 (۴ دروازه سخت‌گیرانه)
    participant Consumers as ۶ فرانت‌اند وب + کلاینت سه‌بعدی

    Designer->>Issue: ثبت فرم ساختاریافته UI-TASK (مبنای Dark+RTL fa-IR و اختیاری Light/LTR)
    Issue->>Ops: تولید خودکار <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md
    Designer->>Tokens: هم‌ترازی توکن‌های W3C DTCG تاریک/روشن و تایپوگرافی ۷ زبانه
    Designer->>CI: ارسال PR (Task-UID + Citizen-ID + لینک Figma + امضای DCO -s)
    CI-->>Designer: تایید governance + auto-ci + security-gate + ai-spec-gate
    Tokens-->>Consumers: انتشار قرارداد توکن‌های Dark+RTL و Light/LTR (MR-UI-02)
```

---

## ۳. کالبدشکافی مخزن، فایل‌های مرکزی Figma و جدول کامل نمادهای توکن

### ۳.۱ فایل‌های مرکزی رسمی Figma
| لایه محصول | دامنه / مصرف‌کننده | لینک مرجع رسمی Figma |
| :--- | :--- | :--- |
| **ایندکس خارجی (External Index)** | `metarang.com` (`web-nextjs`) | [مشاهده فایل Figma ایندکس خارجی](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **ایندکس داخلی (Internal Index)** | `world.metarang.com` (`app-reactjs`) | [مشاهده فایل Figma ایندکس داخلی](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **محیط‌های سه‌بعدی (WebGL & VR)** | رابط فضایی (`world-3d-client` و VR) | [مشاهده فایل Figma محیط‌های سه‌بعدی](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### ۳.۲ سلسله‌مراتب دایرکتوری و پوشش راستی‌آزمایی‌شده دارایی‌ها (`AUDIT-v2026.12.19-R3`)
الگوی قطعی مسیر دارایی‌ها: `<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — فایل‌های `colors-dark.json` (`10` توکن، `base_standard: true`)، `colors-light.json` (`10` توکن)، `typography.json` (`3` خانواده فونت) و `CHANGELOG.md`. (پوشه‌های `components/`، `foundations/` و `icons-and-assets/` فعلاً خالی با `.gitkeep` هستند و در `MR-UI-02`/`MR-UI-05` تکمیل می‌شوند.)
- `01-external-index/` و `02-internal-index/` — ساختار بسترها (`web-desktop`، `web-mobile`) در چهار حالت `{dark,light}/{rtl,ltr}` (فعلاً `.gitkeep`؛ اقلام تحویلی در `MR-UI-04`).
- `03-3d-environments/` — بسترهای `web-desktop`، `web-mobile` و `vr-headset` (`avatar-selection-screen`، `post-avatar-inworld-hud`، `ui-studio-hud-customizer`). یافته ممیزی (`SEC-UI-02`): تمام `119/119` تصویر ثبت‌شده (`13.07 MB`) فعلاً صرفاً در `light/ltr/.../en/` قرار دارند و مسیر خط مبنای `dark/rtl/fa` دارای `0/119` دارایی است که در `MR-UI-04` اصلاح می‌شود.
- `04-community-concepts/` و `05-contributors/TEMPLATE-contributor.json` — طرح‌های مفهومی جامعه و اسکیما پرونده شهروندی طراحان (`HM-xxxx`).
- `.github/` — فایل‌های `workflows/metarang-core.yml`، `CODEOWNERS`، `PULL_REQUEST_TEMPLATE.md` و ۴ فرم ایشو YAML (`ui-task.yml`، `design-system-update.yml`، `design-bug.yml`، `ux-improvement.yml` و `ISSUE-STANDARD.md`).

### ۳.۳ جدول کامل نمادهای نمایه‌شده (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| نام نماد | نوع | صادرشده | فایل و خط | نقش / قرارداد |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | بله | `00-design-system/tokens/colors-dark.json:5` | پالت برند خط مبنای تاریک (`#00D2FF`، `#38BDF8`، `#14B8A6`، `#4C1D95`، `#F3E5AB`) |
| `color.surface (dark)` | `design-token-group` | بله | `00-design-system/tokens/colors-dark.json:12` | پس‌زمینه اصلی `#090D16`، کارت شیشه‌ای `rgba(17,25,40,0.75)` و حاشیه شیشه‌ای |
| `color.text (dark)` | `design-token-group` | بله | `00-design-system/tokens/colors-dark.json:17` | متن اصلی `#F8FAFC` (`18.57:1`) و متن ثانویه `#94A3B8` (`7.58:1`) |
| `color.brand (light)` | `design-token-group` | بله | `00-design-system/tokens/colors-light.json:5` | پالت برند تم روشن (`#0284C7`، `#0EA5E9`، `#0D9488`، `#5B21B6`، `#D97706`) |
| `color.surface (light)` | `design-token-group` | بله | `00-design-system/tokens/colors-light.json:12` | پس‌زمینه `#F8FAFC`، کارت شیشه‌ای `rgba(255,255,255,0.80)` و حاشیه |
| `color.text (light)` | `design-token-group` | بله | `00-design-system/tokens/colors-light.json:17` | متن اصلی `#0F172A` (`17.06:1`) و متن ثانویه `#475569` (`7.24:1`) |
| `typography.families` | `design-token-group` | بله | `00-design-system/tokens/typography.json:3` | فونت‌های `rtl_persian_arabic` (`Vazirmatn, IRANSansX`)، `ltr_latin_cyrillic` (`Inter, Plus Jakarta Sans`) و `ltr_cjk` (`Noto Sans SC`) |
| `ui-task` | `issue-form` | بله | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | فرم ساختاریافته تسک UI/UX با پیش‌فرض RTL |
| `design-system-update` | `issue-form` | بله | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | فرم پیشنهاد تغییر توکن‌ها و کامپوننت‌ها |
| `TEMPLATE-contributor` | `json-schema-template` | بله | `05-contributors/TEMPLATE-contributor.json:1` | قالب پروفایل طراحان شهروند متارنگ (`HM-0000000`) |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | دروازه‌های چهارگانه حاکمیت، auto-ci، امنیت و AI Spec در `ci-actions@v2` |

---

## ۴. ماتریس توکن‌های طراحی، ممیزی WCAG 2.1 و قرارداد مصرف بین‌مخزنی

### ۴.۱ ممیزی نسبت کنتراست رنگ‌ها بر مبنای WCAG 2.1

| مسیر توکن | خط مبنای تاریک (`#090D16`، `base_standard: true`) | کنتراست تاریک | حالت روشن (`#F8FAFC`) | کنتراست روشن |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1` (فقط متن بزرگ؛ اصلاح در `MR-UI-03`) |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1` (مردود AA؛ اصلاح در `MR-UI-03`)** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1` (فقط متن بزرگ؛ اصلاح در `MR-UI-03`) |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1` (مردود AA؛ اصلاح در `MR-UI-03`)** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1` (فقط متن بزرگ؛ اصلاح در `MR-UI-03`) |

### ۴.۲ الگوی مرجع متغیرهای CSS (خط مبنای Dark Mode + RTL فارسی `fa-IR` به Light / LTR)

<div dir="ltr">

```css
/* Primary Reference Baseline: Dark Mode + RTL Persian (fa-IR) */
:root,
[data-theme="dark"] {
  color-scheme: dark;
  --mr-bg-primary: #090d16;
  --mr-surface-glass: rgba(17, 25, 40, 0.75);
  --mr-border-glass: rgba(255, 255, 255, 0.12);
  --mr-text-primary: #f8fafc;
  --mr-text-secondary: #94a3b8;
  --mr-brand-cyan: #00d2ff;
  --mr-font-rtl: "Vazirmatn", "IRANSansX", sans-serif;
  --mr-font-ltr: "Inter", "Plus Jakarta Sans", sans-serif;
}

/* Clean Theming Override: Light Mode */
[data-theme="light"] {
  color-scheme: light;
  --mr-bg-primary: #f8fafc;
  --mr-surface-glass: rgba(255, 255, 255, 0.80);
  --mr-border-glass: rgba(15, 23, 42, 0.10);
  --mr-text-primary: #0f172a;
  --mr-text-secondary: #475569;
  --mr-brand-cyan: #0284c7;
}

/* Logical RTL/LTR Typography Binding (web-nextjs, app-reactjs, sso-web, admin-panel, shop-3d-web, faqhub-web) */
html[dir="rtl"] { font-family: var(--mr-font-rtl); }
html[dir="ltr"] { font-family: var(--mr-font-ltr); }
```

</div>

> **نقشه راه قرارداد بین‌مخزنی (`MR-UI-02`):** در حال حاضر `ui-ux` فقط فایل‌های خام DTCG JSON را نگهداری می‌کند و فاقد `package.json`، بیلد Style Dictionary یا پریست Tailwind v4 است. تسک `MR-UI-02` بسته `@world-of-metarang/ui-tokens` را برای مصرف قطعی در `web-nextjs`، `app-reactjs`، `sso-web`، `admin-panel`، `shop-3d-web` و `faqhub-web` منتشر می‌کند.

---

## ۵. دستورات دقیق اعتبارسنجی محلی و بررسی DesignOps

مخزن `ui-ux` در وضعیت فعلی اسکریپت npm یا فایل تست ندارد؛ اعتبارسنجی تمامی فایل‌های JSON توکن‌ها، اسکیماهای مشارکت‌کنندگان و پایان خط LF با دستورات زیر انجام می‌شود:

<div dir="ltr">

```bash
# ۱. اعتبارسنجی سینتکس توکن‌های W3C DTCG و قالب مشارکت‌کننده
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# ۲. بررسی قوانین Git LFS برای فایل‌های سه‌بعدی (.glb, .fbx)
cat .gitattributes

# ۳. بررسی پایان خط استاندارد LF در تمامی فایل‌های متنی/JSON/YAML/Markdown
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

</div>

---

## ۶. ماتریس محیط اجرا، سیاست دارایی‌ها و پیکربندی

| سیاست / پارامتر | مقدار / استاندارد راستی‌آزمایی‌شده | دامنه | توضیحات |
| :--- | :--- | :--- | :--- |
| **خط مبنای اصلی رابط کاربری** | **حالت تاریک (`#090D16`) + راست‌به‌چپ فارسی (`fa-IR`)** | ۶ وب‌اپ + سه‌بعدی/VR | مقدار `base_standard: true` در `colors-dark.json` و پیش‌فرض RTL در `ui-task.yml` |
| **تم و زبان‌های ثانویه** | حالت روشن (`#F8FAFC`) · عربی `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | کل مصرف‌کنندگان | افزودن فونت ژاپنی `ja-JP` (`Noto Sans JP`) در `MR-UI-03` |
| **فرمت‌های مجاز طراحی** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | خروجی‌های طراحی | الزام نام‌گذاری حروف کوچک انگلیسی `kebab-case` |
| **سیاست حجم و Git LFS** | حداکثر `5 MB` (دوبعدی/مستندات)؛ Git LFS اجباری برای `.glb`، `.fbx` و بالای `10 MB` | `.gitattributes` | توسعه قوانین LFS/WebP برای تصاویر حجیم در `MR-UI-05` |
| **ورک‌فلوهای DesignOps** | `.github/workflows/metarang-core.yml` فعال (`pr-guard.yml` و `issue-scaffold.yml` در صف استقرار) | `.github/workflows/` | پیاده‌سازی ورک‌فلوهای غایب در بسته کاری P0 با شناسه `MR-UI-01` |
| **متغیرهای محیطی** | بدون نیاز (`0` متغیر محیطی) | کل مخزن | مخزن اعلانی توکن‌ها و دارایی‌های بصری |

---

## ۷. حاکمیت چهاردروازه‌ای بدون استثنای `ci-actions@v2`

هر Pull Request روی شاخه `main` یا `staging` توسط `.github/workflows/metarang-core.yml` و `WORLD-OF-METARANG/ci-actions@v2` کنترل می‌شود:

1. **`governance` (`reusable-pr-governance.yml@v2`):** الزام عنوان Conventional Commit، شناسه `Task-UID`، شناسه `Citizen-ID`، امضای DCO (`git commit -s`)، اتصال به ایشوی مخزن و تیک خوردن تعهدنامه حقوقی و لایسنس.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`):** اعتبارسنجی یکپارچگی JSON/YAML در `00-design-system/tokens/`، `05-contributors/` و `.github/ISSUE_TEMPLATE/`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** اسکن Gitleaks، تحلیل Semgrep SAST، بررسی Trivy، پایان خط LF و پین کردن ۴۰ کاراکتری SHA بدون هیچ استثنای خطی.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** بررسی معیارهای پذیرش PR، فایل تحویل دوزبانه `docs/tasks/<TASK-UID>/README.md` و تطابق ۷ زبانه در برابر زیر‌ایشوی مرتبط.

> **بدهی پایه‌ای CI و DesignOps ثبت‌شده (`MR-UI-01`):** ورک‌فلوهای `pr-guard.yml` و `issue-scaffold.yml` فعلاً روی `origin/main` غایب هستند، فایل `scaffold_result.json` در ریشه باقی مانده و `metarang-core.yml:37` مقدار `security-gate` را در `ai-spec-gate.needs` ندارد که همگی در بسته کاری P0 (`MR-UI-01`) ثبت شده‌اند.

---

## ۸. گردش‌کار ایشومحور `task-hub`، ثبت امتیاز XP و خزانه‌های حاکمیتی

تمامی مشارکت‌های طراحی و سیستم دیزاین تابع الگوی ایشومحور **متاورس رنگ (متارنگ)** هستند:

1. پیش از پوش کردن هر شاخه، ایشوی موج والد در `WORLD-OF-METARANG/task-hub` (اپیک `#97` و موج دوم `#101` برای `MR-README-02-WAVE2`) را بررسی کرده و زیر‌ایشوی مخزن (`WORLD-OF-METARANG/ui-ux#<num>`) را از طریق GitHub Sub-Issues API متصل کنید.
2. تمامی کامیت‌ها را با `git commit -s` امضا کرده، گزارش تحویل دوزبانه را در `docs/tasks/<TASK-UID>/README.md` قرار دهید و قالب ۴ بخشی PR (`Task-UID`، `Citizen-ID`، `Parent Hub Issue` و `Closes WORLD-OF-METARANG/ui-ux#<num>`) را تکمیل نمایید.
3. مشارکت‌های تاییدشده به‌صورت خودکار در **دفترکل منصفانه امتیاز XP و رزومه بین‌المللی** (`WORLD-OF-METARANG/task-hub`) ثبت می‌شوند.

### پیوندهای همگام‌سازی‌شده ۵ خزانه حاکمیتی (`AUDIT-v2026.12.19-R3`)
- **خزانه ۱ (`audit-engine`):** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` و `technical-analysis.json` (`schema_version: 2.3.0`)
- **خزانه ۲ (`code-graph`):** `snapshots/repos/ui-ux.symbols.json`
- **خزانه ۳ (`repo-topology`):** `topology/agents-guides/ui-ux.GEMINI.md`
- **خزانه ۴ (`executive-specs`):** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **خزانه ۵ (`metarang-media`):** `geo-dossiers/ui-ux.md`

---

<!-- METARANG-GOV-GRAPH:START -->
## گراف زندهٔ حاکمیت، توپولوژی میان‌مخزنی و گوگل‌شیت مرکزی

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **نقش رسمی و لایهٔ معماری:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **مسیر تحویل GOV-STAGE-11:** مسیر استاندارد `PR -> main` با گیت‌های حاکمیتی (`dokploy_stage_enabled: false`)
- **مخزن‌های صفحهٔ کنترل حاکمیت:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [قانون اساسی زنده `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **تأمین‌کنندگان بالادستی:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **مصرف‌کنندگان پایین‌دستی (همتایان `LOCKSTEP`):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **الگوریتم‌های ثبت‌شدهٔ هسته (`GOV-ALGO-10`):** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [رجیستری مرکزی](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **گوگل‌شیت مرکزی ۱۰ تبه (لینک‌های مستقیم عمومی با سطح Commenter):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
