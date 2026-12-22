<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div dir="rtl" lang="ar-SA" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ar-SA" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**اللغات الرسمية (٧/٧):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **الدور المعماري (`ui-ux-design-systems` · `REPO-018`):** نظام التصميم الرسمي، وسجل رموز التصميم W3C DTCG (وفق خط الأساس المرجعي **الوضع الداكن Dark Mode + الاتجاه من اليمين إلى اليسار بالفارسية `fa-IR`**)، وأرشيف مواصفات واجهات HUD ثلاثية الأبعاد والواقع الافتراضي، ومركز حوكمة DesignOps لجميع واجهات الويب الست وعملاء 3D/VR في **عالم متارنغ (ميتافيرس الألوان)** (`WORLD-OF-METARANG`).
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

المرجع الرسمي مفتوح المصدر لـ **معمارية واجهة وتجربة المستخدم (UI/UX)، وسجل رموز التصميم W3C، ومركز مواصفات DesignOps** (`GNU AGPL-3.0-only`) لعالم الميتافيرس الموازي ثلاثي الأبعاد المكون من ٤٠ مستودعاً **عالم متارنغ (ميتافيرس الألوان)**. يعتمد المعيار الهندسي البصري لمتارنغ **الوضع الداكن (`#090D16`، ملف `colors-dark.json` بقيمة `base_standard: true`) + الفارسية من اليمين إلى اليسار (`fa-IR`، خطوط `Vazirmatn`/`IRANSansX`)** كخط أساس مرجعي أول، مع دعم نظيف للانتقال إلى **الوضع الفاتح (`#F8FAFC`)** و**العربية من اليمين إلى اليسار (`ar-SA`)** و**اللغات الدولية من اليسار إلى اليمين (`en-US` و`ru-RU` و`zh-CN` و`tr-TR` و`ja-JP`)** عبر الويب والهاتف وUnity WebGL ونظارات الواقع الافتراضي VR.

---

## ١. الدور المعماري وجدول التصنيف الحوكمي رباعي الأبعاد (4D Taxonomy)

يحدّد `WORLD-OF-METARANG/ui-ux` (`REPO-018`) رموز التصميم البصرية (`00-design-system/tokens/`)، ونماذج تذاكر التصميم الهيكلية YAML (`.github/ISSUE_TEMPLATE/`)، وروابط ملفات Figma الرئيسية، والهيكل المجلدي ذي الإصدارات (`01-external-index/` و`02-internal-index/` و`03-3d-environments/` و`04-community-concepts/` و`05-contributors/`) التي تخدم `web-nextjs` و`app-reactjs` و`sso-web` و`admin-panel` و`shop-3d-web` و`faqhub-web` و`world-3d-client`. جرى التحقق من كل قيمة أدناه مقابل الالتزام المرجعي `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`AUDIT-v2026.12.19-R3`).

| البعد الحوكمي | القيمة الموثّقة ميدانياً | مصدر الدليل |
| :--- | :--- | :--- |
| **معرّف المستودع والاسم** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **الترخيص والملكية** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **الفرع العلمي** | `ui-ux-design-systems` (`stage4-ui-i18n`، الموجة `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **مستوى التنفيذ** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | تدقيق البنية والرموز |
| **مستوى الحرجية والجاهزية** | `Tier-2-Core-Domain` · **`88%`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **تجزئة الالتزام المرجعي** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **حجم المستودع** | `218` ملفاً متتبَّعاً (`107` PNG + `12` JPG = `13.07 MB`، `53` MD، `27` `.gitkeep`، `6` YML، `5` JSON، `0` `.pyc`) · `358` سطر رموز/إعدادات/سير عمل | فحص Git الحتمي |
| **الرموز والاختبارات** | **`11`** رمز توكن/نموذج/سير عمل · **`0`** اختبار آلي / `0` سكربت بناء npm (مجدول في `MR-UI-02` و`MR-UI-03`) | `ui-ux.symbols.json` |
| **النظراء ذوو القفل الذري** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | تدقيق المستهلكين العابر للمستودعات |

---

## ٢. البنية المعمارية العابرة للمستودعات ومخططات DesignOps

### ٢.١ معمارية رموز التصميم متعددة الأسطح واستهلاك الواجهات الأمامية

```mermaid
flowchart LR
    FIGMA["ملفات Figma الرئيسية الرسمية<br/>الفهرس الخارجي · الداخلي · 3D/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json (خط الأساس الأول)<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>٧ لغات · افتراضي fa-IR RTL"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL سطح المكتب/الهاتف · VR → world-3d-client"]
    TOK --> APPS["بوابات الويب في المنظومة<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### ٢.٢ دورة حياة DesignOps القائمة على التذاكر وتدفق خط أساس السمات

```mermaid
sequenceDiagram
    autonumber
    participant Designer as مصمم UI/UX / المعماري
    participant Issue as نماذج تذاكر GitHub (ui-task.yml)
    participant Ops as أتمتة DesignOps (MR-UI-01)
    participant Tokens as 00-design-system/tokens (أساس Dark+RTL)
    participant CI as ci-actions@v2 (البوابات الأربع الصارمة)
    participant Consumers as ٦ واجهات ويب + عميل 3D

    Designer->>Issue: فتح نموذج UI-TASK (أساس Dark+RTL fa-IR واختيارياً Light/LTR)
    Issue->>Ops: توليد <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md
    Designer->>Tokens: مواءمة رموز W3C DTCG الداكنة/الفاتحة وطباعة ٧ لغات
    Designer->>CI: فتح PR (Task-UID + Citizen-ID + رابط Figma + توقيع DCO -s)
    CI-->>Designer: التحقق من governance وauto-ci وsecurity-gate وai-spec-gate
    Tokens-->>Consumers: نشر عقود رموز Dark+RTL وLight/LTR (MR-UI-02)
```

---

## ٣. تشريح المستودع وملفات Figma الرئيسية وجدول رموز التصميم الكامل

### ٣.١ مساحات عمل Figma الرئيسية الرسمية
| طبقة المنتج | السطح / المستهلك المستهدف | رابط Figma الرسمي |
| :--- | :--- | :--- |
| **الفهرس الخارجي (External Index)** | `metarang.com` (`web-nextjs`) | [ملف Figma الرئيسي للفهرس الخارجي](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **الفهرس الداخلي (Internal Index)** | `world.metarang.com` (`app-reactjs`) | [ملف Figma الرئيسي للفهرس الداخلي](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **البيئات ثلاثية الأبعاد (WebGL & VR)** | واجهة HUD المكانية (`world-3d-client` وVR) | [ملف Figma الرئيسي للبيئات ثلاثية الأبعاد](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### ٣.٢ الهيكل المجلدي وتغطية الأصول الموثّقة (`AUDIT-v2026.12.19-R3`)
قاعدة المسار الحتمية: `<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — `colors-dark.json` (`10` رموز، `base_standard: true`) و`colors-light.json` (`10` رموز) و`typography.json` (`3` عائلات خطوط) و`CHANGELOG.md` (بينما `components/` و`foundations/` و`icons-and-assets/` حالياً هياكل `.gitkeep` فارغة مُجدوَلة ضمن `MR-UI-02`/`MR-UI-05`).
- `01-external-index/` و`02-internal-index/` — مجلدات المنصات (`web-desktop` و`web-mobile`) عبر `{dark,light}/{rtl,ltr}` (حالياً ملفات `.gitkeep`؛ المخرجات مجدولة ضمن `MR-UI-04`).
- `03-3d-environments/` — `web-desktop` و`web-mobile` و`vr-headset` (`avatar-selection-screen` و`post-avatar-inworld-hud` و`ui-studio-hud-customizer`). ملاحظة التدقيق (`SEC-UI-02`): توجد `119/119` صورة مرفوعة (`13.07 MB`) حصراً تحت `light/ltr/.../en/` مقابل `0/119` تحت خط الأساس `dark/rtl/fa` — ويُعالج ذلك في `MR-UI-04`.
- `04-community-concepts/` و`05-contributors/TEMPLATE-contributor.json` — مفاهيم المجتمع ومخطط ملف المصمم المواطن (`HM-xxxx`).
- `.github/` — `workflows/metarang-core.yml` و`CODEOWNERS` و`PULL_REQUEST_TEMPLATE.md` و٤ نماذج تذاكر YAML (`ui-task.yml` و`design-system-update.yml` و`design-bug.yml` و`ux-improvement.yml` و`ISSUE-STANDARD.md`).

### ٣.٣ جدول الرموز المفهرسة الكامل (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| اسم الرمز | النوع | مُصدَّر | الملف والسطر | الدور / العقد |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | نعم | `00-design-system/tokens/colors-dark.json:5` | لوحة ألوان العلامة لخط الأساس الداكن (`#00D2FF` و`#38BDF8` و`#14B8A6` و`#4C1D95` و`#F3E5AB`) |
| `color.surface (dark)` | `design-token-group` | نعم | `00-design-system/tokens/colors-dark.json:12` | الخلفية الأساسية `#090D16` والبطاقة الزجاجية `rgba(17,25,40,0.75)` والحدود |
| `color.text (dark)` | `design-token-group` | نعم | `00-design-system/tokens/colors-dark.json:17` | النص الأساسي `#F8FAFC` (`18.57:1`) والثانوي `#94A3B8` (`7.58:1`) |
| `color.brand (light)` | `design-token-group` | نعم | `00-design-system/tokens/colors-light.json:5` | لوحة ألوان العلامة للوضع الفاتح (`#0284C7` و`#0EA5E9` و`#0D9488` و`#5B21B6` و`#D97706`) |
| `color.surface (light)` | `design-token-group` | نعم | `00-design-system/tokens/colors-light.json:12` | خلفية `#F8FAFC` والبطاقة الزجاجية `rgba(255,255,255,0.80)` والحدود |
| `color.text (light)` | `design-token-group` | نعم | `00-design-system/tokens/colors-light.json:17` | النص الأساسي `#0F172A` (`17.06:1`) والثانوي `#475569` (`7.24:1`) |
| `typography.families` | `design-token-group` | نعم | `00-design-system/tokens/typography.json:3` | عائلات `rtl_persian_arabic` (`Vazirmatn, IRANSansX`) و`ltr_latin_cyrillic` (`Inter, Plus Jakarta Sans`) و`ltr_cjk` (`Noto Sans SC`) |
| `ui-task` | `issue-form` | نعم | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | نموذج مهمة UI/UX المهيكل مع RTL افتراضياً |
| `design-system-update` | `issue-form` | نعم | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | نموذج تحديث رموز ومكونات نظام التصميم |
| `TEMPLATE-contributor` | `json-schema-template` | نعم | `05-contributors/TEMPLATE-contributor.json:1` | مخطط تعريف المصمم المواطن (`HM-0000000`) |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | بوابات `ci-actions@v2` الموحدة للحوكمة والاختبار والأمان ومواصفات الذكاء الاصطناعي |

---

## ٤. مصفوفة رموز التصميم وتدقيق تباين WCAG 2.1 وعقد الاستهلاك العابر للمستودعات

### ٤.١ تدقيق رموز ألوان W3C DTCG ونسب التباين WCAG 2.1

| مسار الرمز | خط الأساس الداكن (`#090D16`، `base_standard: true`) | تباين الداكن | الوضع الفاتح (`#F8FAFC`) | تباين الفاتح |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1` (للنص الكبير فقط؛ يُصلح في `MR-UI-03`) |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1` (يفشل AA؛ يُصلح في `MR-UI-03`)** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1` (للنص الكبير فقط؛ يُصلح في `MR-UI-03`) |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1` (يفشل AA؛ يُصلح في `MR-UI-03`)** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1` (للنص الكبير فقط؛ يُصلح في `MR-UI-03`) |

### ٤.٢ نمط متغيرات CSS المرجعي (أساس الوضع الداكن + RTL نحو الفاتح / LTR)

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

> **خارطة طريق عقد المستهلكين (`MR-UI-02`):** يوفّر `ui-ux` حالياً ملفات DTCG JSON خام دون `package.json` أو مخرجات Style Dictionary أو إعداد Tailwind v4. ستُصدر مهمة `MR-UI-02` حزمة `@world-of-metarang/ui-tokens` لتستهلكها `web-nextjs` و`app-reactjs` و`sso-web` و`admin-panel` و`shop-3d-web` و`faqhub-web` بصورة حتمية.

---

## ٥. أوامر التحقق المحلي وفحص DesignOps الدقيقة

لا يحتوي `ui-ux` حالياً على سكربتات npm أو اختبارات آلية؛ يُتحقّق من صحة ملفات رموز W3C DTCG ومخططات المساهمين ونهايات أسطر LF عبر:

<div dir="ltr">

```bash
# 1. التحقق من صحة JSON لجميع رموز W3C DTCG وقالب المساهم
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# 2. التحقق من قواعد Git LFS لأصول التصميم ثلاثية الأبعاد (.glb و.fbx)
cat .gitattributes

# 3. التحقق من نهايات أسطر LF الصارمة عبر ملفات النصوص وJSON وYAML وMarkdown
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

</div>

---

## ٦. مصفوفة البيئة وسياسة الأصول والتكوين

| السياسة / المعامل | القيمة / المعيار الموثّق | النطاق | ملاحظات |
| :--- | :--- | :--- | :--- |
| **خط أساس الواجهة الأول** | **الوضع الداكن (`#090D16`) + الفارسية RTL (`fa-IR`)** | ٦ تطبيقات ويب + 3D/VR | قيمة `base_standard: true` في `colors-dark.json` وRTL افتراضياً في `ui-task.yml` |
| **السمة واللغات الثانوية** | الوضع الفاتح (`#F8FAFC`) · العربية `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | جميع المستهلكين | إضافة خط اليابانية `ja-JP` (`Noto Sans JP`) في `MR-UI-03` |
| **الصيغ التصميمية المسموحة** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | مخرجات التصميم | إلزام التسمية بحروف إنجليزية صغيرة `kebab-case` |
| **سياسة الحجم وGit LFS** | `<= 5 MB` (ثنائي الأبعاد/مستندات)؛ Git LFS إلزامي لـ `.glb` و`.fbx` وما يتجاوز `10 MB` | `.gitattributes` | توسيع قواعد LFS/WebP للصور النقطية (`MR-UI-05`) |
| **مسارات عمل DesignOps** | `.github/workflows/metarang-core.yml` نشط (`pr-guard.yml` و`issue-scaffold.yml` قيد الإنشاء) | `.github/workflows/` | مسجّلة كأولوية P0 ضمن حزمة `MR-UI-01` |
| **متغيرات البيئة** | غير مطلوبة (`0` متغيرات بيئة) | المستودع بالكامل | مستودع تصريحي للرموز والأصول |

---

## ٧. حوكمة بوابات الجودة والأمان الأربع `ci-actions@v2` بلا استثناء

يخضع كل طلب سحب PR يستهدف `main` أو `staging` لسير عمل `.github/workflows/metarang-core.yml` المرتبط بـ `WORLD-OF-METARANG/ci-actions@v2`:

1. **`governance` (`reusable-pr-governance.yml@v2`):** يفرض عنوان Conventional Commit ومعرّف `Task-UID` ومعرّف المواطن `Citizen-ID` وتوقيع DCO (`git commit -s`) وإغلاق التذكرة ومربعات الترخيص المحدَّدة.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`):** يتحقق من سلامة ملفات JSON/YAML في `00-design-system/tokens/` و`05-contributors/` و`.github/ISSUE_TEMPLATE/`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** يفرض فحص الأسرار Gitleaks وSemgrep SAST وTrivy ونهايات LF وتثبيت SHA من ٤٠ حرفاً دون أي تجاوزات مضمَّنة.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** يراجع معايير القبول وملف التسليم ثنائي اللغة `docs/tasks/<TASK-UID>/README.md` وتطابق اللغات السبع مقابل التذكرة الفرعية.

> **معالجة خط أساس CI وDesignOps المسجّلة (`MR-UI-01`):** لا يزال ملفا `pr-guard.yml` و`issue-scaffold.yml` غائبين عن `origin/main`، ويوجد ملف `scaffold_result.json` يتيم في الجذر، ويغيب `security-gate` عن `ai-spec-gate.needs` في السطر ٣٧ — وكلها مجدولة كأولوية P0 في `MR-UI-01`.

---

## ٨. سير عمل `task-hub` وسجل نقاط الخبرة XP وخزائن الحوكمة الخمس

تتبع كل مساهمات التصميم ونظام التصميم سير العمل القائم على التذاكر لمنظومة **عالم متارنغ (ميتافيرس الألوان)**:

1. قبل دفع أي فرع، تحقّق من تذكرة الموجة الأم في `WORLD-OF-METARANG/task-hub` (الملحمة `#97` وتذكرة الموجة `#101` لـ `MR-README-02-WAVE2`) واربط التذكرة الفرعية (`WORLD-OF-METARANG/ui-ux#<num>`) عبر GitHub Sub-Issues API.
2. وقّع كل التزام عبر `git commit -s`، وأضف ملف التسليم ثنائي اللغة `docs/tasks/<TASK-UID>/README.md`، واستكمل قالب PR الرباعي (`Task-UID` و`Citizen-ID` و`Parent Hub Issue` و`Closes WORLD-OF-METARANG/ui-ux#<num>`).
3. تحصل مساهمات التصميم والرموز المعتمدة تلقائياً على **نقاط الخبرة XP** في دفتر `WORLD-OF-METARANG/task-hub` للسيرة الدولية مفتوحة المصدر.

### روابط خزائن الحوكمة الخمس المتزامنة (`AUDIT-v2026.12.19-R3`)
- **الخزينة ١ (`audit-engine`):** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` و`technical-analysis.json` (`schema_version: 2.3.0`)
- **الخزينة ٢ (`code-graph`):** `snapshots/repos/ui-ux.symbols.json`
- **الخزينة ٣ (`repo-topology`):** `topology/agents-guides/ui-ux.GEMINI.md`
- **الخزينة ٤ (`executive-specs`):** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **الخزينة ٥ (`metarang-media`):** `geo-dossiers/ui-ux.md`

---

<!-- METARANG-GOV-GRAPH:START -->
## مخطط الحوكمة الحي وطوبولوجيا المستودعات وجدول البيانات المركزي

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **الدور المعماري والطبقة:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **مسار التسليم GOV-STAGE-11:** مسار قياسي محكوم بالبوابات `PR -> main` (`dokploy_stage_enabled: false`)
- **مستودعات مستوى التحكم الحوكمي:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [الدستور الحي `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **المزودون الأعلى (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **المستهلكون الأدنى (أقران `LOCKSTEP`):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **الخوارزميات الأساسية المسجلة (`GOV-ALGO-10`):** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [السجل المركزي](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **جدول Google المركزي ذو 10 علامات تبويب (روابط مباشرة للتعليق):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->

</div>
