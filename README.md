<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="en-US" />
</div>

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Official Languages (7/7):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **Architectural Role (`ui-ux-design-systems` · `REPO-018`):** Official Design System, W3C DTCG Design Token Registry (`Dark Mode + RTL Persian fa-IR` primary reference baseline), Spatial 3D/VR HUD Specification Archive, and DesignOps Governance Hub serving all 6 web frontends and 3D/VR clients of **WORLD-OF-METARANG**.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

Official open-source **UI/UX Architecture, W3C Design Tokens Registry & DesignOps Specification Hub** (`GNU AGPL-3.0-only`) for the 40-repository **WORLD-OF-METARANG** 3D parallel world metaverse. MetaRang's canonical visual engineering baseline locks **Dark Mode (`#090D16`, `colors-dark.json` `base_standard: true`) + RTL Persian (`fa-IR`, `Vazirmatn`/`IRANSansX`)** as the primary reference baseline, cleanly themed and localized into **Light Mode (`#F8FAFC`)**, **RTL Arabic (`ar-SA`)**, and **LTR international locales (`en-US`, `ru-RU`, `zh-CN`, `tr-TR`, `ja-JP`)** across Web (`metarang.com`, `world.metarang.com`), Mobile, Unity WebGL 3D, and VR Headset surfaces.

---

## 1. Architectural Role & 4D Governance Taxonomy

`WORLD-OF-METARANG/ui-ux` (`REPO-018`) defines the visual tokens (`00-design-system/tokens/`), structured YAML design task intake forms (`.github/ISSUE_TEMPLATE/`), master Figma consolidation links, and versioned multi-surface asset hierarchy (`01-external-index/`, `02-internal-index/`, `03-3d-environments/`, `04-community-concepts/`, `05-contributors/`) governing `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, and `world-3d-client`. Every metric below is verified against baseline commit `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`AUDIT-v2026.12.19-R3`).

| Governance Dimension | Verified Ground-Truth Value | Evidence Source |
| :--- | :--- | :--- |
| **Repository ID & Slug** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **License & Ownership** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **Science Branch** | `ui-ux-design-systems` (`stage4-ui-i18n`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **Execution Plane** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | Directory & token audit |
| **Criticality & Readiness** | `Tier-2-Core-Domain` · **`88%`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **Baseline Commit SHA** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **Codebase Footprint** | `218` tracked files (`107` PNG + `12` JPG = `13.07 MB`, `53` MD, `27` `.gitkeep`, `6` YML, `5` JSON, `0` `.pyc`) · `358` token/config/workflow LOC | Deterministic Git scan |
| **Symbols & Tests** | **`11`** indexed token/form/workflow symbols · **`0`** automated tests / `0` npm token build scripts (remediation tracked in `MR-UI-02` & `MR-UI-03`) | `ui-ux.symbols.json` |
| **Atomic-Lock Peers** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | Cross-repo consumer audit |

---

## 2. Cross-Repository Architecture & DesignOps Flow Diagrams

### 2.1 Multi-Surface Design Token & Frontend Consumption Architecture

```mermaid
flowchart LR
    FIGMA["Official Master Figma Workspaces<br/>External · Internal · 3D/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json (Primary Baseline)<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>7 Locales · fa-IR RTL Default"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL Desktop/Mobile · VR → world-3d-client"]
    TOK --> APPS["Ecosystem Web Portals<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### 2.2 Target DesignOps Issue-First Lifecycle & Theme Baseline Flow

```mermaid
sequenceDiagram
    autonumber
    participant Designer as UI/UX Designer / Architect
    participant Issue as GitHub Issue Forms (ui-task.yml)
    participant Ops as DesignOps Automation (MR-UI-01)
    participant Tokens as 00-design-system/tokens (Dark+RTL Baseline)
    participant CI as ci-actions@v2 (4 Hard Gates)
    participant Consumers as 6 Web Frontends + 3D Client

    Designer->>Issue: Open structured UI-TASK (Dark+RTL fa-IR primary, Light/LTR optional)
    Issue->>Ops: Scaffold <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md
    Designer->>Tokens: Align W3C DTCG colors-dark/light & 7-locale typography
    Designer->>CI: Open PR (Task-UID + Citizen-ID + Figma URL + DCO -s)
    CI-->>Designer: Verify governance + auto-ci + security-gate + ai-spec-gate
    Tokens-->>Consumers: Publish Dark+RTL baseline & Light/LTR token contracts (MR-UI-02)
```

---

## 3. Codebase Anatomy, Master Figma Files & Exported Token Symbols

### 3.1 Official Master Figma Workspaces
| Product Layer | Target Surface / Consumer | Official Master Figma Link |
| :--- | :--- | :--- |
| **External Index** | `metarang.com` (`web-nextjs`) | [External Index Master Figma](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **Internal Index** | `world.metarang.com` (`app-reactjs`) | [Internal Index Master Figma](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **3D Environments (WebGL & VR)** | Spatial HUD (`world-3d-client` & VR) | [3D Environments Master Figma](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### 3.2 Directory Hierarchy & Verified Asset Coverage (`AUDIT-v2026.12.19-R3`)
Deterministic asset path convention: `<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — `colors-dark.json` (`10` tokens, `base_standard: true`), `colors-light.json` (`10` tokens), `typography.json` (`3` font families), and `CHANGELOG.md`. (`components/`, `foundations/`, `icons-and-assets/` are currently `.gitkeep` shells tracked under `MR-UI-02`/`MR-UI-05`.)
- `01-external-index/` & `02-internal-index/` — Platform folders (`web-desktop`, `web-mobile`) across `{dark,light}/{rtl,ltr}` (currently `.gitkeep` stubs; deliverables scheduled under `MR-UI-04`).
- `03-3d-environments/` — `web-desktop`, `web-mobile`, and `vr-headset` across `{dark,light}/{rtl,ltr}` (`avatar-selection-screen`, `post-avatar-inworld-hud`, `ui-studio-hud-customizer`). Forensic audit note (`SEC-UI-02`): `119/119` committed PNG/JPG assets (`13.07 MB`) currently live only in `light/ltr/.../en/` while `dark/rtl/fa` has `0/119` assets — remediated via `MR-UI-04`.
- `04-community-concepts/` & `05-contributors/TEMPLATE-contributor.json` — Experimental concepts and Citizen-ID (`HM-xxxx`) designer profile schema.
- `.github/` — `workflows/metarang-core.yml`, `CODEOWNERS`, `PULL_REQUEST_TEMPLATE.md`, and 4 YAML Issue Forms (`ui-task.yml`, `design-system-update.yml`, `design-bug.yml`, `ux-improvement.yml`, `ISSUE-STANDARD.md`).

### 3.3 Complete Indexed Symbols Table (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| Symbol Name | Kind | Exported | File & Line | Role / Contract |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | Yes | `00-design-system/tokens/colors-dark.json:5` | Primary Dark baseline brand palette (`#00D2FF`, `#38BDF8`, `#14B8A6`, `#4C1D95`, `#F3E5AB`) |
| `color.surface (dark)` | `design-token-group` | Yes | `00-design-system/tokens/colors-dark.json:12` | Primary `#090D16` background, `rgba(17,25,40,0.75)` glass card, glass border |
| `color.text (dark)` | `design-token-group` | Yes | `00-design-system/tokens/colors-dark.json:17` | `#F8FAFC` primary (`18.57:1`) and `#94A3B8` secondary (`7.58:1`) text |
| `color.brand (light)` | `design-token-group` | Yes | `00-design-system/tokens/colors-light.json:5` | Light theme brand palette (`#0284C7`, `#0EA5E9`, `#0D9488`, `#5B21B6`, `#D97706`) |
| `color.surface (light)` | `design-token-group` | Yes | `00-design-system/tokens/colors-light.json:12` | `#F8FAFC` background, `rgba(255,255,255,0.80)` glass card, slate border |
| `color.text (light)` | `design-token-group` | Yes | `00-design-system/tokens/colors-light.json:17` | `#0F172A` primary (`17.06:1`) and `#475569` secondary (`7.24:1`) text |
| `typography.families` | `design-token-group` | Yes | `00-design-system/tokens/typography.json:3` | `rtl_persian_arabic` (`Vazirmatn, IRANSansX`), `ltr_latin_cyrillic` (`Inter, Plus Jakarta Sans`), `ltr_cjk` (`Noto Sans SC`) |
| `ui-task` | `issue-form` | Yes | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | Structured Dark/Light + RTL-default UI/UX task form |
| `design-system-update` | `issue-form` | Yes | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | Design tokens & component update proposal form |
| `TEMPLATE-contributor` | `json-schema-template` | Yes | `05-contributors/TEMPLATE-contributor.json:1` | Verified MetaRang Citizen designer profile schema (`HM-0000000`) |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | Unified `ci-actions@v2` governance, auto-ci, security & AI spec gates |

---

## 4. Design Token Matrix, WCAG 2.1 Audit & Cross-Repo Consumption Contract

### 4.1 Verified W3C DTCG Color Tokens & WCAG 2.1 Contrast Audit

| Token Path | Dark Mode Baseline (`#090D16`, `base_standard: true`) | Dark Contrast | Light Mode (`#F8FAFC`) | Light Contrast |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1` (Large-Only; fix in `MR-UI-03`) |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1` (FAIL AA; fix in `MR-UI-03`)** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1` (Large-Only; fix in `MR-UI-03`) |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1` (FAIL AA; fix in `MR-UI-03`)** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1` (Large-Only; fix in `MR-UI-03`) |

### 4.2 Reference CSS Custom Properties Pattern (Dark Mode + RTL `fa-IR` Baseline -> Light / LTR)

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

> **Cross-Repo Contract Roadmap (`MR-UI-02`):** Today `ui-ux` ships raw DTCG JSON without `package.json`, Style Dictionary builds, or a Tailwind v4 `@theme` preset. `MR-UI-02` introduces `@world-of-metarang/ui-tokens` so `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, and `faqhub-web` consume versioned tokens deterministically.

---

## 5. Exact Local Validation & DesignOps Inspection Commands

`ui-ux` currently contains zero npm scripts or automated test files; validate all W3C DTCG token JSON files, contributor schemas, and LF line endings with:

```bash
# 1. Validate all W3C DTCG design tokens and contributor templates
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# 2. Verify Git LFS tracking for 3D design assets (.glb, .fbx)
cat .gitattributes

# 3. Verify strict LF line endings across all text/JSON/YAML/Markdown files
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

---

## 6. Environment, Asset Policy & Runtime Configuration Matrix

| Policy / Parameter | Verified Value / Standard | Scope | Notes |
| :--- | :--- | :--- | :--- |
| **Primary UI Baseline** | **Dark Mode (`#090D16`) + RTL Persian (`fa-IR`)** | All 6 Web Apps + 3D/VR | `colors-dark.json` sets `"base_standard": true`; RTL default in `ui-task.yml` |
| **Secondary Theme / Locales** | Light Mode (`#F8FAFC`) · `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | All Consumers | Add `ja-JP` (`Noto Sans JP`) in `typography.json` (`MR-UI-03`) |
| **Allowed Design Formats** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | Design Deliverables | Enforce lowercase `kebab-case` filenames |
| **File Size & Git LFS Policy** | `<= 5 MB` (2D/docs); mandatory Git LFS for `.glb`, `.fbx`, and `> 10 MB` | `.gitattributes` | Extend LFS/WebP rules to raster captures (`MR-UI-05`) |
| **DesignOps Workflows** | `.github/workflows/metarang-core.yml` active (`pr-guard.yml` & `issue-scaffold.yml` pending) | `.github/workflows/` | Missing DesignOps workflows tracked as P0 in `MR-UI-01` |
| **Environment Variables** | None required (`0` runtime env vars) | Repository-wide | Pure declarative token/asset repository |

---

## 7. Zero-Override 4-Gate `ci-actions@v2` Governance

Every Pull Request targeting `main` or `staging` runs `.github/workflows/metarang-core.yml` invoking `WORLD-OF-METARANG/ci-actions@v2`:

1. **`governance` (`reusable-pr-governance.yml@v2`):** Enforces Conventional Commit PR title, `Task-UID`, `Citizen-ID`, DCO `Signed-off-by` commits (`git commit -s`), linked issue closure, and checked DCO/License checkboxes.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`):** Validates JSON/YAML integrity across `00-design-system/tokens/`, `05-contributors/`, and `.github/ISSUE_TEMPLATE/`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Enforces Gitleaks secret scanning, Semgrep SAST, Trivy checks, strict LF line endings, and 40-char Commit SHA pinning with zero inline scanner suppressions.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Validates PR acceptance criteria, bilingual `docs/tasks/<TASK-UID>/README.md`, and 7-language parity against the linked sub-issue.

> **Tracked Baseline CI & DesignOps Remediation (`MR-UI-01`):** `.github/workflows/pr-guard.yml` and `issue-scaffold.yml` are currently absent on `origin/main`, orphaned `scaffold_result.json` resides in root, and `metarang-core.yml:37` omits `security-gate` from `ai-spec-gate.needs` — all scheduled as P0 work package `MR-UI-01`.

---

## 8. `task-hub` Issue-First Workflow, XP Attribution & Governance Vaults

All UI/UX and Design System contributions follow the **WORLD-OF-METARANG** issue-first governance workflow:

1. Resolve the parent Wave Hub Issue in `WORLD-OF-METARANG/task-hub` (Epic `#97` / Wave `#101` for `MR-README-02-WAVE2`) and attach the repository sub-issue (`WORLD-OF-METARANG/ui-ux#<num>`) via GitHub's native Sub-Issues API **before** pushing any branch.
2. Sign every commit with `git commit -s`, include bilingual handoff documentation in `docs/tasks/<TASK-UID>/README.md`, and complete the 4-section bilingual PR template (`Task-UID`, `Citizen-ID`, `Parent Hub Issue`, `Closes WORLD-OF-METARANG/ui-ux#<num>`).
3. Approved design and token contributions automatically earn **XP Equity** in `WORLD-OF-METARANG/task-hub` for verified international open-source resumes.

### Synchronized 5-Vault Governance Links (`AUDIT-v2026.12.19-R3`)
- **Vault 1 (`audit-engine`):** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` & `technical-analysis.json` (`schema_version: 2.3.0`)
- **Vault 2 (`code-graph`):** `snapshots/repos/ui-ux.symbols.json`
- **Vault 3 (`repo-topology`):** `topology/agents-guides/ui-ux.GEMINI.md`
- **Vault 4 (`executive-specs`):** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **Vault 5 (`metarang-media`):** `geo-dossiers/ui-ux.md`

---

<!-- METARANG-GOV-GRAPH:START -->
## Live Governance, Cross-Repo Topology & Master Sheet Graph

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Canonical Role & Layer:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **GOV-STAGE-11 Delivery Route:** Direct governance-gated `PR -> main` (`dokploy_stage_enabled: false`)
- **Governance Control Plane:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Living Constitution `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Upstream Providers:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Downstream Consumers (`LOCKSTEP` Peers):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **Cataloged Core Algorithms (`GOV-ALGO-10`):** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [Central Registry](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Live 10-Tab Master Google Sheet (Public Commenter Deep-Links):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
