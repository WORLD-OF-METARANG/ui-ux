<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div dir="ltr" lang="ja-JP" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ja-JP" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**公式言語 (7/7):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **アーキテクチャ上の役割 (`ui-ux-design-systems` · `REPO-018`):** **Metarang オープンソースメタバース**（`WORLD-OF-METARANG`）の全 6 Web フロントエンドおよび 3D/VR クライアントを支える公式デザインシステム、W3C DTCG デザイントークンレジストリ（**ダークモード + ペルシア語 RTL `fa-IR`** を一次基準ベースラインとする）、空間 3D/VR HUD 仕様アーカイブおよび DesignOps ガバナンスハブ。
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

40 リポジトリ構成の **Metarang オープンソースメタバース** における公式オープンソース **UI/UX アーキテクチャ・W3C デザイントークンレジストリ・DesignOps 仕様ハブ**（`GNU AGPL-3.0-only`）です。Metarang の視覚設計標準は **ダークモード（`#090D16`、`colors-dark.json` の `base_standard: true`）+ ペルシア語 RTL（`fa-IR`, `Vazirmatn`/`IRANSansX`）** を一次リファレンス基準として固定し、Web（`metarang.com`, `world.metarang.com`）、モバイル、Unity WebGL 3D、VR ヘッドセット全体で **ライトモード（`#F8FAFC`）**、**アラビア語 RTL（`ar-SA`）**、**国際 LTR ロケール（`en-US`, `ru-RU`, `zh-CN`, `tr-TR`, `ja-JP`）** へのクリーンなテーマ・多言語展開を定義します。

---

## 1. アーキテクチャ上の役割と 4 次元ガバナンス分類 (4D Taxonomy)

`WORLD-OF-METARANG/ui-ux`（`REPO-018`）は、視覚トークン（`00-design-system/tokens/`）、構造化 YAML デザインタスクフォーム（`.github/ISSUE_TEMPLATE/`）、公式マスター Figma 統合リンク、およびバージョン管理されたアセット階層（`01-external-index/`, `02-internal-index/`, `03-3d-environments/`, `04-community-concepts/`, `05-contributors/`）を定義し、`web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client` を統括します。以下の全指標はベースラインコミット `83a0c9e74d475974c7270535ecc4d067c0ca9e25`（`AUDIT-v2026.12.19-R3`）に対して検証済みです。

| ガバナンス次元 | 検証済み実測値 | 根拠ソース |
| :--- | :--- | :--- |
| **リポジトリ ID / スラッグ** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **ライセンス / 所有者** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **科学ブランチ** | `ui-ux-design-systems` (`stage4-ui-i18n`, Wave `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **実行プレーン** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | ディレクトリ・トークン監査 |
| **重要度 / 成熟度** | `Tier-2-Core-Domain` · **`88%`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **ベースライン SHA** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **リポジトリ規模** | 追跡ファイル `218` 件（PNG `107` 件 + JPG `12` 件 = `13.07 MB`, MD `53` 件, `.gitkeep` `27` 件, YML `6` 件, JSON `5` 件, `.pyc` `0` 件）· トークン/設定/ワークフロー `358` LOC | 決定的 Git スキャン |
| **シンボル / テスト** | インデックス済みシンボル **`11`** 件 · 自動テスト **`0`** 件 / npm トークンビルドスクリプト `0` 件（`MR-UI-02`・`MR-UI-03` で整備予定） | `ui-ux.symbols.json` |
| **アトミックロック連携先** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | リポジトリ横断利用監査 |

---

## 2. リポジトリ横断アーキテクチャと DesignOps フロー図

### 2.1 マルチサーフェス・デザイントークンおよびフロントエンド利用構成

```mermaid
flowchart LR
    FIGMA["公式マスター Figma ワークスペース<br/>外部インデックス · 内部インデックス · 3D/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json（一次基準ベースライン）<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>7 ロケール · fa-IR RTL 既定"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL Desktop/Mobile · VR → world-3d-client"]
    TOK --> APPS["エコシステム Web ポータル<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### 2.2 目標 DesignOps Issue-First ライフサイクルとテーマ基準フロー

```mermaid
sequenceDiagram
    autonumber
    participant Designer as UI/UX デザイナー / アーキテクト
    participant Issue as GitHub Issue フォーム (ui-task.yml)
    participant Ops as DesignOps 自動化 (MR-UI-01)
    participant Tokens as 00-design-system/tokens (Dark+RTL 基準)
    participant CI as ci-actions@v2 (4段階ゼロオーバーライド品質ゲート)
    participant Consumers as 6 Web フロントエンド + 3D クライアント

    Designer->>Issue: 構造化 UI-TASK を起票（Dark+RTL fa-IR 必須、Light/LTR は任意）
    Issue->>Ops: <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md を自動生成
    Designer->>Tokens: W3C DTCG ダーク/ライトトークンと 7 言語タイポグラフィを整合
    Designer->>CI: PR 作成（Task-UID + Citizen-ID + Figma URL + DCO -s）
    CI-->>Designer: governance + auto-ci + security-gate + ai-spec-gate 検証
    Tokens-->>Consumers: Dark+RTL 基準および Light/LTR トークン契約を配信 (MR-UI-02)
```

---

## 3. リポジトリ構造・マスター Figma ファイル・公開シンボル一覧

### 3.1 公式マスター Figma ワークスペース
| プロダクト層 | 対象サーフェス / 利用側 | 公式マスター Figma リンク |
| :--- | :--- | :--- |
| **外部インデックス (External Index)** | `metarang.com` (`web-nextjs`) | [外部インデックス マスター Figma](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **内部インデックス (Internal Index)** | `world.metarang.com` (`app-reactjs`) | [内部インデックス マスター Figma](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **3D 環境 (WebGL & VR)** | 空間 HUD (`world-3d-client` / VR) | [3D 環境 マスター Figma](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### 3.2 ディレクトリ階層と検証済みアセット充足率 (`AUDIT-v2026.12.19-R3`)
決定的アセットパス規約: `<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — `colors-dark.json`（`10` トークン、`base_standard: true`）、`colors-light.json`（`10` トークン）、`typography.json`（`3` フォントファミリー）、`CHANGELOG.md`（`components/`, `foundations/`, `icons-and-assets/` は現在 `.gitkeep` のみで `MR-UI-02`/`MR-UI-05` で実装予定）。
- `01-external-index/` および `02-internal-index/` — `{dark,light}/{rtl,ltr}` 配下の `web-desktop`/`web-mobile` フォルダ（現在 `.gitkeep` のみ、`MR-UI-04` で整備予定）。
- `03-3d-environments/` — `web-desktop`, `web-mobile`, `vr-headset`（`avatar-selection-screen`, `post-avatar-inworld-hud`, `ui-studio-hud-customizer`）。フォレンジック監査所見（`SEC-UI-02`）：登録済み画像 `119/119` 件（`13.07 MB`）がすべて `light/ltr/.../en/` のみに存在し、一次基準 `dark/rtl/fa` は `0/119` 件であるため `MR-UI-04` で是正予定。
- `04-community-concepts/` および `05-contributors/TEMPLATE-contributor.json` — コミュニティ案および市民デザイナープロフィールスキーマ（`HM-xxxx`）。
- `.github/` — `workflows/metarang-core.yml`, `CODEOWNERS`, `PULL_REQUEST_TEMPLATE.md` および 4 種の YAML Issue フォーム（`ui-task.yml`, `design-system-update.yml`, `design-bug.yml`, `ux-improvement.yml`, `ISSUE-STANDARD.md`）。

### 3.3 インデックス済みシンボル完全表 (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| シンボル名 | 種別 | 公開 | ファイル・行 | 役割 / 契約 |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | 公開 | `00-design-system/tokens/colors-dark.json:5` | ダーク基準ブランドカラー（`#00D2FF`, `#38BDF8`, `#14B8A6`, `#4C1D95`, `#F3E5AB`） |
| `color.surface (dark)` | `design-token-group` | 公開 | `00-design-system/tokens/colors-dark.json:12` | 主背景 `#090D16`、グラスカード `rgba(17,25,40,0.75)`、ボーダー |
| `color.text (dark)` | `design-token-group` | 公開 | `00-design-system/tokens/colors-dark.json:17` | 主テキスト `#F8FAFC`（`18.57:1`）、副テキスト `#94A3B8`（`7.58:1`） |
| `color.brand (light)` | `design-token-group` | 公開 | `00-design-system/tokens/colors-light.json:5` | ライトテーマブランドカラー（`#0284C7`, `#0EA5E9`, `#0D9488`, `#5B21B6`, `#D97706`） |
| `color.surface (light)` | `design-token-group` | 公開 | `00-design-system/tokens/colors-light.json:12` | 背景 `#F8FAFC`、グラスカード `rgba(255,255,255,0.80)`、ボーダー |
| `color.text (light)` | `design-token-group` | 公開 | `00-design-system/tokens/colors-light.json:17` | 主テキスト `#0F172A`（`17.06:1`）、副テキスト `#475569`（`7.24:1`） |
| `typography.families` | `design-token-group` | 公開 | `00-design-system/tokens/typography.json:3` | `rtl_persian_arabic`（`Vazirmatn, IRANSansX`）, `ltr_latin_cyrillic`（`Inter, Plus Jakarta Sans`）, `ltr_cjk`（`Noto Sans SC`） |
| `ui-task` | `issue-form` | 公開 | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | RTL 既定の構造化 UI/UX タスク起票フォーム |
| `design-system-update` | `issue-form` | 公開 | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | デザイントークン・コンポーネント更新提案フォーム |
| `TEMPLATE-contributor` | `json-schema-template` | 公開 | `05-contributors/TEMPLATE-contributor.json:1` | Metarang 市民デザイナープロフィール定義テンプレート（`HM-0000000`） |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | 統合 `ci-actions@v2` ガバナンス・auto-ci・セキュリティ・AI 仕様ゲート |

---

## 4. デザイントークン表・WCAG 2.1 コントラスト監査・利用契約

### 4.1 W3C DTCG カラートークンおよび WCAG 2.1 コントラスト検証

| トークンパス | ダーク基準 (`#090D16`, `base_standard: true`) | ダーク比 | ライトテーマ (`#F8FAFC`) | ライト比 |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1`（大文字のみ；`MR-UI-03` で修正） |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1`（AA 不合格；`MR-UI-03` で修正）** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1`（大文字のみ；`MR-UI-03` で修正） |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1`（AA 不合格；`MR-UI-03` で修正）** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1`（大文字のみ；`MR-UI-03` で修正） |

### 4.2 リファレンス CSS カスタムプロパティ定義（Dark Mode + RTL `fa-IR` 基準 → Light / LTR）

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

> **リポジトリ横断契約ロードマップ (`MR-UI-02`):** 現在 `ui-ux` は `package.json`、Style Dictionary ビルド、Tailwind v4 `@theme` プリセットを持たない生の DTCG JSON のみを提供しています。`MR-UI-02` により `@world-of-metarang/ui-tokens` を公開し、6 つの Web フロントエンド（`web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`）がバージョン管理されたトークンを直接参照できるようになります。

---

## 5. 正確なローカル検証・DesignOps チェックコマンド

現在 `ui-ux` には npm スクリプトや自動テストが存在しないため、W3C DTCG JSON トークン、コントリビュータースキーマ、LF 改行コードは以下のコマンドで検証します：

```bash
# 1. 全 W3C DTCG デザイントークンおよびコントリビューターテンプレートの JSON 検証
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# 2. 3D デザインアセット (.glb, .fbx) の Git LFS 設定確認
cat .gitattributes

# 3. 全テキスト/JSON/YAML/Markdown ファイルの厳密な LF 改行検証
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

---

## 6. 環境・アセットポリシー・設定マトリクス

| ポリシー / パラメータ | 検証済み標準値 | 適用範囲 | 備考 |
| :--- | :--- | :--- | :--- |
| **一次 UI ベースライン** | **ダークモード (`#090D16`) + ペルシア語 RTL (`fa-IR`)** | 6 Web アプリ + 3D/VR | `colors-dark.json` に `"base_standard": true`、`ui-task.yml` に RTL 既定 |
| **二次テーマ・ロケール** | ライトモード (`#F8FAFC`) · `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | 全利用側 | `MR-UI-03` で `ja-JP`（`Noto Sans JP`）を `typography.json` に追加 |
| **許可フォーマット** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | デザイン成果物 | 小文字 `kebab-case` ファイル名を強制 |
| **サイズ・Git LFS 方針** | 2D/文書 `<= 5 MB`；`.glb`, `.fbx` および `> 10 MB` は Git LFS 必須 | `.gitattributes` | ラスター画像への LFS/WebP 展開を `MR-UI-05` で実施 |
| **DesignOps ワークフロー** | `.github/workflows/metarang-core.yml` 有効（`pr-guard.yml`・`issue-scaffold.yml` 未配備） | `.github/workflows/` | 欠落ワークフローを P0 `MR-UI-01` で実装予定 |
| **環境変数** | 不要（環境変数 `0` 個） | リポジトリ全体 | 純粋な宣言的トークン・アセットリポジトリ |

---

## 7. `ci-actions@v2` 4段階ゼロオーバーライド品質ゲート

`main` または `staging` 向けの全 Pull Request は `.github/workflows/metarang-core.yml` 経由で `WORLD-OF-METARANG/ci-actions@v2` により統制されます：

1. **`governance` (`reusable-pr-governance.yml@v2`):** Conventional Commit PR タイトル、`Task-UID`、`Citizen-ID`、DCO 署名（`git commit -s`）、紐付け Issue クローズ記述および DCO/ライセンス同意チェックを強制。
2. **`auto-ci` (`reusable-auto-ci.yml@v2`):** `00-design-system/tokens/`, `05-contributors/`, `.github/ISSUE_TEMPLATE/` の JSON/YAML 整合性を検証。
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Gitleaks、Semgrep SAST、Trivy、厳格な LF 改行、40 文字 Commit SHA 固定をインライン例外なしで強制。
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** PR 受入基準、バイリンガル `docs/tasks/<TASK-UID>/README.md`、7 言語整合性をサブ Issue に対して検証。

> **記録済みベースライン CI / DesignOps 課題 (`MR-UI-01`):** `origin/main` には `pr-guard.yml` と `issue-scaffold.yml` が存在せず、ルートに孤立した `scaffold_result.json` が残り、`metarang-core.yml:37` では `ai-spec-gate.needs` に `security-gate` が欠落しています — すべて P0 作業パッケージ `MR-UI-01` として登録済みです。

---

## 8. `task-hub` Issue-First ワークフロー・XP 帰属・5 大ガバナンス保管庫

すべての UI/UX およびデザインシステムへの貢献は **Metarang オープンソースメタバース** の Issue-First 規約に従います：

1. ブランチをプッシュする前に、`WORLD-OF-METARANG/task-hub` の親 Wave Issue（Epic `#97` / `MR-README-02-WAVE2` 用 Wave `#101`）を確認し、リポジトリ側サブ Issue（`WORLD-OF-METARANG/ui-ux#<num>`）を GitHub Sub-Issues API で紐付けます。
2. すべてのコミットに `git commit -s` で DCO 署名を付与し、バイリンガル `docs/tasks/<TASK-UID>/README.md` と 4 セクション構成の PR テンプレート（`Task-UID`, `Citizen-ID`, `Parent Hub Issue`, `Closes WORLD-OF-METARANG/ui-ux#<num>`）を記入します。
3. 承認されたデザイン・トークン貢献は `WORLD-OF-METARANG/task-hub` の **XP 公平台帳および国際オープンソース履歴書**へ自動加算されます。

### 同期済み 5 大ガバナンス保管庫リンク (`AUDIT-v2026.12.19-R3`)
- **保管庫 1 (`audit-engine`):** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` および `technical-analysis.json` (`schema_version: 2.3.0`)
- **保管庫 2 (`code-graph`):** `snapshots/repos/ui-ux.symbols.json`
- **保管庫 3 (`repo-topology`):** `topology/agents-guides/ui-ux.GEMINI.md`
- **保管庫 4 (`executive-specs`):** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **保管庫 5 (`metarang-media`):** `geo-dossiers/ui-ux.md`

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## ライブ・ガバナンス、リポジトリ間トポロジー＆マスターシート・グラフ

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **標準ロールとアーキテクチャ層:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **GOV-STAGE-11 デリバリー経路:** 標準ガバナンス保護 `PR -> main` (`dokploy_stage_enabled: false`)
- **ガバナンス制御プレーン:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [リビング憲法 `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **上流プロバイダー:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **下流コンシューマー（`LOCKSTEP` ピア）:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **登録済みコアアルゴリズム（`GOV-ALGO-10`）:** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [中央レジストリ](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **ライブ 10 タブ Master Google Sheet（公開コメント権限ディープリンク）:** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
