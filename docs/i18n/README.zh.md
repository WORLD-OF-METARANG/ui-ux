<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div dir="ltr" lang="zh-CN" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="zh-CN" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**官方语言 (7/7):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **架构角色 (`ui-ux-design-systems` · `REPO-018`)：** **Metarang 国际开源元宇宙**（`WORLD-OF-METARANG`）官方设计系统、W3C DTCG 设计令牌注册表（以**深色模式 + 波斯语 RTL `fa-IR`** 为核心参考基准）、3D/VR 空间 HUD 规范档案库与 DesignOps 治理枢纽，服务全部 6 大 Web 前端与 3D/VR 客户端。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

**Metarang 国际开源元宇宙**（40 仓库生态）官方开源 **UI/UX 架构、W3C 设计令牌注册表与 DesignOps 规范中心**（`GNU AGPL-3.0-only`）。Metarang 视觉工程基线将 **深色模式（`#090D16`，`colors-dark.json` 中 `base_standard: true`）+ 波斯语 RTL（`fa-IR`，`Vazirmatn`/`IRANSansX`）** 锁定为主参考基准，并平滑扩展至 **浅色模式（`#F8FAFC`）**、**阿拉伯语 RTL（`ar-SA`）** 以及 **国际 LTR 语言（`en-US`、`ru-RU`、`zh-CN`、`tr-TR`、`ja-JP`）**，覆盖 Web（`metarang.com`、`world.metarang.com`）、移动端、Unity WebGL 3D 与 VR 头显界面。

---

## 1. 架构角色与四维治理分类法 (4D Taxonomy)

`WORLD-OF-METARANG/ui-ux` (`REPO-018`) 定义视觉令牌（`00-design-system/tokens/`）、结构化 YAML 设计任务表单（`.github/ISSUE_TEMPLATE/`）、官方主 Figma 汇总链接及版本化多端资产目录树（`01-external-index/`、`02-internal-index/`、`03-3d-environments/`、`04-community-concepts/`、`05-contributors/`），面向 `web-nextjs`、`app-reactjs`、`sso-web`、`admin-panel`、`shop-3d-web`、`faqhub-web` 与 `world-3d-client`。以下指标均基于基线提交 `83a0c9e74d475974c7270535ecc4d067c0ca9e25`（`AUDIT-v2026.12.19-R3`）核验。

| 治理维度 | 核验真值 | 证据来源 |
| :--- | :--- | :--- |
| **仓库 ID 与标识** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **许可证与所有者** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **科学分支** | `ui-ux-design-systems` (`stage4-ui-i18n`，波次 `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **执行平面** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | 目录与令牌审计 |
| **关键等级与就绪度** | `Tier-2-Core-Domain` · **`88%`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **基线提交 SHA** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **仓库规模** | `218` 个受控文件（`107` PNG + `12` JPG = `13.07 MB`、`53` MD、`27` `.gitkeep`、`6` YML、`5` JSON、`0` `.pyc`）· `358` 行令牌/配置/工作流 | 确定性 Git 扫描 |
| **符号与测试** | **`11`** 个已索引令牌/表单/工作流符号 · **`0`** 个自动化测试 / `0` 个 npm 令牌构建脚本（已规划至 `MR-UI-02` 与 `MR-UI-03`） | `ui-ux.symbols.json` |
| **原子锁对等仓库** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | 跨仓库消费方审计 |

---

## 2. 跨仓库架构与 DesignOps 流程图

### 2.1 多端设计令牌与前端消费架构

```mermaid
flowchart LR
    FIGMA["官方主 Figma 工作区<br/>外部索引 · 内部索引 · 3D/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json（主参考基准）<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>7 语言 · fa-IR RTL 默认基准"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL 桌面/移动 · VR → world-3d-client"]
    TOK --> APPS["生态 Web 门户<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### 2.2 目标 DesignOps Issue-First 生命周期与主题基准流

```mermaid
sequenceDiagram
    autonumber
    participant Designer as UI/UX 设计师 / 架构师
    participant Issue as GitHub Issue 表单 (ui-task.yml)
    participant Ops as DesignOps 自动化 (MR-UI-01)
    participant Tokens as 00-design-system/tokens (Dark+RTL 基准)
    participant CI as ci-actions@v2 (四重零妥协门禁)
    participant Consumers as 6 大 Web 前端 + 3D 客户端

    Designer->>Issue: 提交结构化 UI-TASK（默认 Dark+RTL fa-IR，可选 Light/LTR）
    Issue->>Ops: 自动生成 <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md
    Designer->>Tokens: 对齐 W3C DTCG 深色/浅色令牌与 7 语言排版
    Designer->>CI: 提交 PR（Task-UID + Citizen-ID + Figma 链接 + DCO -s）
    CI-->>Designer: 校验 governance + auto-ci + security-gate + ai-spec-gate
    Tokens-->>Consumers: 发布 Dark+RTL 与 Light/LTR 令牌契约 (MR-UI-02)
```

---

## 3. 代码库解剖、主 Figma 文件与完整导出符号表

### 3.1 官方主 Figma 工作区
| 产品层级 | 目标终端 / 消费方 | 官方主 Figma 链接 |
| :--- | :--- | :--- |
| **外部索引 (External Index)** | `metarang.com` (`web-nextjs`) | [外部索引主 Figma 文件](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **内部索引 (Internal Index)** | `world.metarang.com` (`app-reactjs`) | [内部索引主 Figma 文件](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **3D 环境 (WebGL & VR)** | 空间 HUD (`world-3d-client` 与 VR) | [3D 环境主 Figma 文件](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### 3.2 目录层次与核验资产覆盖率 (`AUDIT-v2026.12.19-R3`)
确定性资产路径规范：`<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — `colors-dark.json`（`10` 项，`base_standard: true`）、`colors-light.json`（`10` 项）、`typography.json`（`3` 组字体族）与 `CHANGELOG.md`（`components/`、`foundations/`、`icons-and-assets/` 当前为 `.gitkeep` 占位，纳入 `MR-UI-02`/`MR-UI-05`）。
- `01-external-index/` 与 `02-internal-index/` — 覆盖 `{dark,light}/{rtl,ltr}` 的 `web-desktop`/`web-mobile` 目录（当前为 `.gitkeep` 占位，交付纳入 `MR-UI-04`）。
- `03-3d-environments/` — 含 `web-desktop`、`web-mobile` 与 `vr-headset`（`avatar-selection-screen`、`post-avatar-inworld-hud`、`ui-studio-hud-customizer`）。审计发现（`SEC-UI-02`）：已提交的 `119/119` 张图像（`13.07 MB`）目前全部位于 `light/ltr/.../en/`，而 `dark/rtl/fa` 主基准为 `0/119`，将通过 `MR-UI-04` 补齐。
- `04-community-concepts/` 与 `05-contributors/TEMPLATE-contributor.json` — 社区概念与公民设计师档案模式（`HM-xxxx`）。
- `.github/` — `workflows/metarang-core.yml`、`CODEOWNERS`、`PULL_REQUEST_TEMPLATE.md` 及 4 个 YAML Issue 表单（`ui-task.yml`、`design-system-update.yml`、`design-bug.yml`、`ux-improvement.yml`、`ISSUE-STANDARD.md`）。

### 3.3 完整已索引符号表 (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| 符号名称 | 类型 | 导出 | 文件与行号 | 职责 / 契约 |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | 是 | `00-design-system/tokens/colors-dark.json:5` | 深色主基准品牌色板（`#00D2FF`、`#38BDF8`、`#14B8A6`、`#4C1D95`、`#F3E5AB`） |
| `color.surface (dark)` | `design-token-group` | 是 | `00-design-system/tokens/colors-dark.json:12` | 主背景 `#090D16`、毛玻璃卡片 `rgba(17,25,40,0.75)` 与边框 |
| `color.text (dark)` | `design-token-group` | 是 | `00-design-system/tokens/colors-dark.json:17` | 主文本 `#F8FAFC`（`18.57:1`）与次文本 `#94A3B8`（`7.58:1`） |
| `color.brand (light)` | `design-token-group` | 是 | `00-design-system/tokens/colors-light.json:5` | 浅色主题品牌色板（`#0284C7`、`#0EA5E9`、`#0D9488`、`#5B21B6`、`#D97706`） |
| `color.surface (light)` | `design-token-group` | 是 | `00-design-system/tokens/colors-light.json:12` | 背景 `#F8FAFC`、毛玻璃卡片 `rgba(255,255,255,0.80)` 与边框 |
| `color.text (light)` | `design-token-group` | 是 | `00-design-system/tokens/colors-light.json:17` | 主文本 `#0F172A`（`17.06:1`）与次文本 `#475569`（`7.24:1`） |
| `typography.families` | `design-token-group` | 是 | `00-design-system/tokens/typography.json:3` | `rtl_persian_arabic`（`Vazirmatn, IRANSansX`）、`ltr_latin_cyrillic`（`Inter, Plus Jakarta Sans`）、`ltr_cjk`（`Noto Sans SC`） |
| `ui-task` | `issue-form` | 是 | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | 默认启用 RTL 的结构化 UI/UX 任务表单 |
| `design-system-update` | `issue-form` | 是 | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | 设计令牌与组件更新提案表单 |
| `TEMPLATE-contributor` | `json-schema-template` | 是 | `05-contributors/TEMPLATE-contributor.json:1` | Metarang 公民设计师档案模板（`HM-0000000`） |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | `ci-actions@v2` 统一治理、auto-ci、安全与 AI 规范门禁 |

---

## 4. 设计令牌矩阵、WCAG 2.1 对比度审计与跨仓库消费契约

### 4.1 W3C DTCG 颜色令牌与 WCAG 2.1 对比度核验

| 令牌路径 | 深色基准 (`#090D16`, `base_standard: true`) | 深色对比度 | 浅色主题 (`#F8FAFC`) | 浅色对比度 |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1`（仅大号文本；`MR-UI-03` 修复） |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1`（未达 AA；`MR-UI-03` 修复）** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1`（仅大号文本；`MR-UI-03` 修复） |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1`（未达 AA；`MR-UI-03` 修复）** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1`（仅大号文本；`MR-UI-03` 修复） |

### 4.2 参考 CSS 自定义属性模式（Dark Mode + RTL `fa-IR` 基准 → Light / LTR）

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

> **跨仓库契约路线图 (`MR-UI-02`)：** 当前 `ui-ux` 仅提供原始 DTCG JSON，尚无 `package.json`、Style Dictionary 构建或 Tailwind v4 `@theme` 预设。`MR-UI-02` 将发布 `@world-of-metarang/ui-tokens`，供 `web-nextjs`、`app-reactjs`、`sso-web`、`admin-panel`、`shop-3d-web` 与 `faqhub-web` 确定性引用。

---

## 5. 精确本地验证与 DesignOps 检查命令

`ui-ux` 当前无 npm 脚本与自动化测试文件，可通过以下命令验证全部 W3C DTCG 令牌 JSON、贡献者模式与 LF 换行：

```bash
# 1. 验证所有 W3C DTCG 设计令牌与贡献者模板的 JSON 合法性
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# 2. 检查 3D 资产（.glb, .fbx）的 Git LFS 追踪配置
cat .gitattributes

# 3. 校验全部文本/JSON/YAML/Markdown 文件采用严格 LF 换行
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

---

## 6. 环境、资产策略与运行时配置矩阵

| 策略 / 参数 | 核验值 / 标准 | 作用域 | 说明 |
| :--- | :--- | :--- | :--- |
| **主 UI 基准** | **深色模式 (`#090D16`) + 波斯语 RTL (`fa-IR`)** | 6 大 Web 应用 + 3D/VR | `colors-dark.json` 设 `"base_standard": true`；`ui-task.yml` 默认 RTL |
| **次级主题 / 语言** | 浅色模式 (`#F8FAFC`) · `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | 全部消费方 | `MR-UI-03` 补充日语 `ja-JP`（`Noto Sans JP`） |
| **允许的设计格式** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | 设计交付物 | 强制小写 `kebab-case` 命名 |
| **体积与 Git LFS 策略** | 2D/文档 `<= 5 MB`；`.glb`、`.fbx` 及 `> 10 MB` 强制 Git LFS | `.gitattributes` | `MR-UI-05` 将 LFS/WebP 扩展至光栅截图 |
| **DesignOps 工作流** | `.github/workflows/metarang-core.yml` 已启用（`pr-guard.yml` 与 `issue-scaffold.yml` 待补建） | `.github/workflows/` | 缺失工作流已登记为 P0 任务 `MR-UI-01` |
| **环境变量** | 无需配置（`0` 个环境变量） | 全仓库 | 纯声明式令牌与资产仓库 |

---

## 7. `ci-actions@v2` 四重零妥协质量门禁

所有面向 `main` 或 `staging` 的 Pull Request 均执行 `.github/workflows/metarang-core.yml` 调用的 `WORLD-OF-METARANG/ci-actions@v2`：

1. **`governance` (`reusable-pr-governance.yml@v2`)：** 强制校验 Conventional Commit 标题、`Task-UID`、`Citizen-ID`、DCO 签名（`git commit -s`）、关联 Issue 关闭及 DCO/许可证勾选框。
2. **`auto-ci` (`reusable-auto-ci.yml@v2`)：** 校验 `00-design-system/tokens/`、`05-contributors/` 与 `.github/ISSUE_TEMPLATE/` 下的 JSON/YAML 完整性。
3. **`security-gate` (`reusable-security-gate.yml@v2`)：** 执行 Gitleaks、Semgrep SAST、Trivy、严格 LF 换行与 40 位 Commit SHA 锁定，禁止任何内联绕过。
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`)：** 校验 PR 验收标准、双语 `docs/tasks/<TASK-UID>/README.md` 及 7 语言文档一致性。

> **已登记基线 CI 与 DesignOps 债务 (`MR-UI-01`)：** `origin/main` 中缺少 `pr-guard.yml` 与 `issue-scaffold.yml`，根目录遗留 `scaffold_result.json`，且 `metarang-core.yml:37` 的 `ai-spec-gate.needs` 未包含 `security-gate`，均已纳入 P0 工作包 `MR-UI-01`。

---

## 8. `task-hub` Issue-First 流程、XP 归属与五大治理金库

所有 UI/UX 与设计系统贡献均遵循 **Metarang 国际开源元宇宙** Issue-First 规范：

1. 推送分支前，在 `WORLD-OF-METARANG/task-hub` 确认所属波次父任务（史诗 `#97` / 波次 `#101` 对应 `MR-README-02-WAVE2`），并通过 GitHub Sub-Issues API 关联子任务（`WORLD-OF-METARANG/ui-ux#<num>`）。
2. 使用 `git commit -s` 签署每次提交，提供双语 `docs/tasks/<TASK-UID>/README.md`，并完整填写 4 段式双语 PR 模板（`Task-UID`、`Citizen-ID`、`Parent Hub Issue`、`Closes WORLD-OF-METARANG/ui-ux#<num>`）。
3. 通过审核的设计与令牌贡献将自动在 `WORLD-OF-METARANG/task-hub` 记录 **XP 积分** 与国际开源履历。

### 五大治理金库同步链接 (`AUDIT-v2026.12.19-R3`)
- **金库 1 (`audit-engine`)：** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` 与 `technical-analysis.json` (`schema_version: 2.3.0`)
- **金库 2 (`code-graph`)：** `snapshots/repos/ui-ux.symbols.json`
- **金库 3 (`repo-topology`)：** `topology/agents-guides/ui-ux.GEMINI.md`
- **金库 4 (`executive-specs`)：** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **金库 5 (`metarang-media`)：** `geo-dossiers/ui-ux.md`

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## 实时治理、跨仓库拓扑与主表（Master Sheet）图谱

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **规范角色与架构层:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **GOV-STAGE-11 交付路径:** 标准受控 `PR -> main` 流程 (`dokploy_stage_enabled: false`)
- **治理控制平面仓库:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [动态治理宪章 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上游提供方:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下游消费方（`LOCKSTEP` 协同节点）:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **已编目核心算法（`GOV-ALGO-10`）:** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [中央注册表](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **10 标签页主 Google Sheet 实时公开链接（Commenter 权限）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
