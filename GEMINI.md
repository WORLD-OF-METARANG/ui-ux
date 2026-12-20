# GEMINI.md — Canonical AI Agent & Gemini CLI Context (`WORLD-OF-METARANG/ui-ux`)

> **Audit Baseline:** `AUDIT-v2026.12.19-R3` · **Baseline SHA:** `83a0c9e74d475974c7270535ecc4d067c0ca9e25`  
> **4D Taxonomy:** `REPO-018` · `ui-ux-design-systems` · `Web-Portal-SSR-SPA` · `Tier-2-Core-Domain` · Readiness `88%`

## 1. Repository Role, Stack & Cross-Repo Topology
- **Repository:** `WORLD-OF-METARANG/ui-ux` (`REPO-018`, `AGPL-3.0-only`)
- **Primary UI Baseline Standard:** **Dark Mode (`#090D16`, `00-design-system/tokens/colors-dark.json` `base_standard: true`) + RTL Persian (`fa-IR`, `Vazirmatn`/`IRANSansX`)** as the primary reference baseline, cleanly themed/localized to **Light Mode (`#F8FAFC`)** and **LTR locales (`en-US`, `ru-RU`, `zh-CN`, `tr-TR`, `ja-JP`)** + **RTL Arabic (`ar-SA`)**.
- **Atomic-Lock Peers:** `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub`.

## 2. Active Forensic Guardrails & Security Invariants (`AUDIT-v2026.12.19-R3`)
- **`SEC-UI-01` (CRITICAL):** Advertised `.github/workflows/pr-guard.yml` and `issue-scaffold.yml` are absent from `.github/workflows/`; orphaned `scaffold_result.json` sits in root.
- **`SEC-UI-02` (HIGH):** `100%` baseline inversion (`0/119` visual assets in `dark/rtl/fa`, `119/119` solely in `light/ltr/en`); `01-external-index/` and `02-internal-index/` have zero deliverables; `48` scaffolded READMEs have blank spec sections.
- **`SEC-UI-03` (HIGH):** WCAG 2.1 AA contrast failures (`dark.deep_purple` `1.77:1`; `light.sky` `2.65:1`; `light.cyan`/`turquoise`/`champagne_gold` `< 4.5:1`); `typography.json` omits `ja-JP` (`Noto Sans JP`) and `CHANGELOG.md:5` still cites "6 languages".
- **`SEC-UI-04` (HIGH):** `.github/workflows/metarang-core.yml:37` omits `security-gate` from `ai-spec-gate.needs`; `.github/CODEOWNERS:11` points to non-existent `/CODEOWNERS`; legacy `@iranpsc/ui-ux-manager` links remain in docs.
- **`SEC-UI-05` (MEDIUM):** No machine-consumable token package (`package.json`, CSS variables, Tailwind v4 `@theme` preset) exists yet for the 6 web frontends.
- **`SEC-UI-06` (MEDIUM):** `.gitattributes` omits `* text=auto eol=lf` and raster LFS/WebP policies (`13.07 MB` raw images); `7` image filenames contain typos (`jepg`, `lable`, `joysyick`).

## 3. Mandatory Verification & Governance Workflow
- **No Direct Main Commits:** Every change requires an approved `WORLD-OF-METARANG/task-hub` `Task-UID`, DCO sign-off (`git commit -s`), valid `Citizen-ID`, and `Closes WORLD-OF-METARANG/ui-ux#<issue>`.
- **Mandatory Local Verification Commands:**
  ```bash
  python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
  python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
  python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
  python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null
  ```
- **7-Language Parity & Task Handoff:** Keep root `README.md` synchronized with `docs/i18n/README.{fa,ar,ru,zh,tr,ja}.md` (`dir="rtl"` for `fa`/`ar`) and document deliverables in bilingual `docs/tasks/<TASK-UID>/README.md`.
