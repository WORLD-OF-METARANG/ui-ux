# MR-README-02-WAVE2 — Full-Depth 7-Language Documentation & Forensic Governance Handoff (`ui-ux`)

## English Architecture & Handoff Summary

- **Task-UID:** `MR-README-02-WAVE2`
- **Citizen-ID:** `HM-2000001` (`@hosseinqadiri`)
- **Parent Wave Hub Issue:** `WORLD-OF-METARANG/task-hub#101` (under Epic `WORLD-OF-METARANG/task-hub#97`)
- **Linked Sub-Issue:** `WORLD-OF-METARANG/ui-ux#22`
- **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Baseline SHA (`origin/main`):** `83a0c9e74d475974c7270535ecc4d067c0ca9e25`

### Deliverables
1. Canonical 8-section code-grounded root `README.md` featuring `<!-- METARANG-7LANG-HEADER-START -->`, `Schema.org SoftwareSourceCode` microdata (`AUDIT-v2026.12.19-R3`), 3 live `audit-engine` SVG badges, 7-language switcher, `mermaid` architecture & DesignOps sequence diagrams, verified WCAG 2.1 contrast matrix for `colors-dark.json` & `colors-light.json`, Dark Mode + RTL Persian (`fa-IR`) primary reference baseline specification, and cross-repo consumption contracts for `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, and `faqhub-web`.
2. Full-depth, un-summarized 8-section translations across all 6 localized docs:
   - `docs/i18n/README.fa.md` (`fa-IR`, `dir="rtl"`)
   - `docs/i18n/README.ar.md` (`ar-SA`, `dir="rtl"`)
   - `docs/i18n/README.ru.md` (`ru-RU`, `dir="ltr"`)
   - `docs/i18n/README.zh.md` (`zh-CN`, `dir="ltr"`)
   - `docs/i18n/README.tr.md` (`tr-TR`, `dir="ltr"`)
   - `docs/i18n/README.ja.md` (`ja-JP`, `dir="ltr"`)
3. Canonical `GEMINI.md` agent guardrail context synchronized with `repo-topology/topology/agents-guides/ui-ux.GEMINI.md`.
4. Synchronized Stage-4 (`stage4-ui-i18n`) records appended to all 5 Governance Vaults (`audit-engine#10`, `code-graph#8`, `repo-topology#7`, `executive-specs#4`, `metarang-media#109`).

### Local Verification Commands
```bash
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null
```

---

<div dir="rtl" lang="fa-IR">

## خلاصه معماری و تحویل تسک (فارسی)

- **شناسه تسک (`Task-UID`):** `MR-README-02-WAVE2`
- **شناسه شهروندی (`Citizen-ID`):** `HM-2000001` (`@hosseinqadiri`)
- **ایشوی موج والد:** `WORLD-OF-METARANG/task-hub#101` (زیرمجموعه اپیک `task-hub#97`)
- **زیر‌ایشوی مخزن:** `WORLD-OF-METARANG/ui-ux#22`
- **نسخه بازرسی:** `AUDIT-v2026.12.19-R3` · **هش پایه (`origin/main`):** `83a0c9e74d475974c7270535ecc4d067c0ca9e25`

### اقلام تحویلی
1. بازنویسی کامل و کدبنیان ۸ بخشی `README.md` انگلیسی با میکرودیتای `Schema.org SoftwareSourceCode`، ۳ نشان زنده `audit-engine`، نمودارهای `mermaid`، ماتریس کنتراست WCAG 2.1، استاندارد مرجع **حالت تاریک (Dark Mode) + راست‌به‌چپ فارسی (`fa-IR`)** و قرارداد مصرف برای ۶ مخزن فرانت‌اند متارنگ.
2. ترجمه کامل و بدون خلاصه‌سازی در تمامی ۶ زبان رسمی در `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (با جهت `dir="rtl"` برای فارسی و عربی و `dir="ltr"` برای سایر زبان‌ها).
3. استقرار فایل مرجع `GEMINI.md` و بایگانی هم‌زمان نتایج کالبدشکافی مرحله ۴ در هر ۵ خزانه حاکمیتی سازمان.
4. اعتبارسنجی محلی تمامی فایل‌های JSON توکن‌های طراحی و پایان خط استاندارد LF.

</div>
