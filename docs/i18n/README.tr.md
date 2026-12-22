<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div dir="ltr" lang="tr-TR" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="tr-TR" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Resmi Diller (7/7):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **Mimari Rol (`ui-ux-design-systems` · `REPO-018`):** **Metarang Açık Kaynak Metaverse** (`WORLD-OF-METARANG`) ekosistemindeki 6 web ön yüzü ve 3B/VR istemcilerine hizmet veren resmi Tasarım Sistemi, W3C DTCG Tasarım Belirteci Kayıt Defteri (**Karanlık Mod + Farsça RTL `fa-IR`** birincil referans tabanı), 3B/VR HUD Şartname Arşivi ve DesignOps Yönetişim Merkezi.
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

40 depolu **Metarang Açık Kaynak Metaverse** 3B paralel dünya platformu için resmi açık kaynak **UI/UX Mimarisi, W3C Tasarım Belirteçleri Kayıt Defteri ve DesignOps Şartname Merkezi** (`GNU AGPL-3.0-only`). Metarang görsel mühendislik tabanı **Karanlık Mod (`#090D16`, `colors-dark.json` `base_standard: true`) + Farsça RTL (`fa-IR`, `Vazirmatn`/`IRANSansX`)** standardını birincil referans olarak kilitler; ardından **Aydınlık Mod (`#F8FAFC`)**, **Arapça RTL (`ar-SA`)** ve **uluslararası LTR dillerine (`en-US`, `ru-RU`, `zh-CN`, `tr-TR`, `ja-JP`)** Web (`metarang.com`, `world.metarang.com`), Mobil, Unity WebGL 3B ve VR yüzeylerinde temiz geçiş sağlar.

---

## 1. Mimari Rol ve 4 Boyutlu Yönetişim Taksonomisi (4D Taxonomy)

`WORLD-OF-METARANG/ui-ux` (`REPO-018`), `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web` ve `world-3d-client` depolarını yöneten görsel belirteçleri (`00-design-system/tokens/`), yapılandırılmış YAML görev formlarını (`.github/ISSUE_TEMPLATE/`), ana Figma bağlantılarını ve sürümlü varlık hiyerarşisini (`01-external-index/`, `02-internal-index/`, `03-3d-environments/`, `04-community-concepts/`, `05-contributors/`) tanımlar. Aşağıdaki her metrik `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`AUDIT-v2026.12.19-R3`) temel commit'ine göre doğrulanmıştır.

| Yönetişim Boyutu | Doğrulanmış Gerçek Değer | Kanıt Kaynağı |
| :--- | :--- | :--- |
| **Depo ID ve Adı** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **Lisans ve Sahiplik** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **Bilim Dalı** | `ui-ux-design-systems` (`stage4-ui-i18n`, Dalga `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **Yürütme Düzlemi** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | Dizin ve belirteç denetimi |
| **Kritiklik ve Hazırlık** | `Tier-2-Core-Domain` · **`%88`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **Temel Commit SHA** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **Depo Ölçeği** | `218` takip edilen dosya (`107` PNG + `12` JPG = `13,07 MB`, `53` MD, `27` `.gitkeep`, `6` YML, `5` JSON, `0` `.pyc`) · `358` satır belirteç/yapılandırma/iş akışı | Deterministik Git taraması |
| **Semboller ve Testler** | **`11`** dizinlenmiş belirteç/form/iş akışı sembolü · **`0`** otomatik test / `0` npm derleme betiği (`MR-UI-02` ve `MR-UI-03` ile planlı) | `ui-ux.symbols.json` |
| **Atomik Kilit Eşleri** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | Depolar arası tüketici denetimi |

---

## 2. Depolar Arası Mimari ve DesignOps Akış Diyagramları

### 2.1 Çok Yüzeyli Tasarım Belirteci ve Ön Yüz Tüketim Mimarisi

```mermaid
flowchart LR
    FIGMA["Resmi Ana Figma Çalışma Alanları<br/>Dış İndeks · İç İndeks · 3B/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json (Birincil Referans)<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>7 Dil · fa-IR RTL Varsayılan"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL Masaüstü/Mobil · VR → world-3d-client"]
    TOK --> APPS["Ekosistem Web Portalları<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### 2.2 Hedef DesignOps Issue-First Yaşam Döngüsü ve Tema Tabanı Akışı

```mermaid
sequenceDiagram
    autonumber
    participant Designer as UI/UX Tasarımcı / Mimar
    participant Issue as GitHub Issue Formları (ui-task.yml)
    participant Ops as DesignOps Otomasyonu (MR-UI-01)
    participant Tokens as 00-design-system/tokens (Dark+RTL Tabanı)
    participant CI as ci-actions@v2 (Dörtlü Zorunlu Kalite Kapısı)
    participant Consumers as 6 Web Ön Yüzü + 3B İstemci

    Designer->>Issue: Yapılandırılmış UI-TASK aç (Dark+RTL fa-IR birincil, Light/LTR isteğe bağlı)
    Issue->>Ops: <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md oluştur
    Designer->>Tokens: W3C DTCG karanlık/aydınlık belirteçleri ve 7 dilli tipografiyi hizala
    Designer->>CI: PR aç (Task-UID + Citizen-ID + Figma URL + DCO -s)
    CI-->>Designer: governance + auto-ci + security-gate + ai-spec-gate doğrula
    Tokens-->>Consumers: Dark+RTL ve Light/LTR belirteç sözleşmelerini yayınla (MR-UI-02)
```

---

## 3. Kod Tabanı Anatomisi, Ana Figma Dosyaları ve Dışa Aktarılan Semboller

### 3.1 Resmi Ana Figma Çalışma Alanları
| Ürün Katmanı | Hedef Yüzey / Tüketici | Resmi Ana Figma Bağlantısı |
| :--- | :--- | :--- |
| **Dış İndeks (External Index)** | `metarang.com` (`web-nextjs`) | [Dış İndeks Ana Figma](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **İç İndeks (Internal Index)** | `world.metarang.com` (`app-reactjs`) | [İç İndeks Ana Figma](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **3B Ortamlar (WebGL & VR)** | Uzamsal HUD (`world-3d-client` ve VR) | [3B Ortamlar Ana Figma](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### 3.2 Dizin Hiyerarşisi ve Doğrulanmış Varlık Kapsamı (`AUDIT-v2026.12.19-R3`)
Deterministik varlık yolu kuralı: `<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — `colors-dark.json` (`10` belirteç, `base_standard: true`), `colors-light.json` (`10` belirteç), `typography.json` (`3` yazı tipi ailesi) ve `CHANGELOG.md` (`components/`, `foundations/`, `icons-and-assets/` şu an `.gitkeep` kabuklarıdır; `MR-UI-02`/`MR-UI-05` kapsamında izlenir).
- `01-external-index/` ve `02-internal-index/` — `{dark,light}/{rtl,ltr}` altında platform dizinleri (`web-desktop`, `web-mobile`; şu an `.gitkeep`, teslimat `MR-UI-04`).
- `03-3d-environments/` — `web-desktop`, `web-mobile` ve `vr-headset` (`avatar-selection-screen`, `post-avatar-inworld-hud`, `ui-studio-hud-customizer`). Denetim bulgusu (`SEC-UI-02`): yüklenen `119/119` görselin tamamı (`13,07 MB`) yalnızca `light/ltr/.../en/` altında olup birincil `dark/rtl/fa` tabanında `0/119` varlık vardır (`MR-UI-04` ile giderilir).
- `04-community-concepts/` ve `05-contributors/TEMPLATE-contributor.json` — Topluluk konseptleri ve Vatandaş Kimliği (`HM-xxxx`) tasarımcı profil şeması.
- `.github/` — `workflows/metarang-core.yml`, `CODEOWNERS`, `PULL_REQUEST_TEMPLATE.md` ve 4 YAML Issue Formu (`ui-task.yml`, `design-system-update.yml`, `design-bug.yml`, `ux-improvement.yml`, `ISSUE-STANDARD.md`).

### 3.3 Tam Dizinlenmiş Semboller Tablosu (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| Sembol Adı | Tür | Dışa Aktarım | Dosya ve Satır | Rol / Sözleşme |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | Evet | `00-design-system/tokens/colors-dark.json:5` | Karanlık taban marka paleti (`#00D2FF`, `#38BDF8`, `#14B8A6`, `#4C1D95`, `#F3E5AB`) |
| `color.surface (dark)` | `design-token-group` | Evet | `00-design-system/tokens/colors-dark.json:12` | Ana `#090D16` arka plan, `rgba(17,25,40,0.75)` cam kart ve kenarlık |
| `color.text (dark)` | `design-token-group` | Evet | `00-design-system/tokens/colors-dark.json:17` | Birincil `#F8FAFC` (`18.57:1`) ve ikincil `#94A3B8` (`7.58:1`) metin |
| `color.brand (light)` | `design-token-group` | Evet | `00-design-system/tokens/colors-light.json:5` | Aydınlık tema marka paleti (`#0284C7`, `#0EA5E9`, `#0D9488`, `#5B21B6`, `#D97706`) |
| `color.surface (light)` | `design-token-group` | Evet | `00-design-system/tokens/colors-light.json:12` | `#F8FAFC` arka plan, `rgba(255,255,255,0.80)` cam kart ve kenarlık |
| `color.text (light)` | `design-token-group` | Evet | `00-design-system/tokens/colors-light.json:17` | Birincil `#0F172A` (`17.06:1`) ve ikincil `#475569` (`7.24:1`) metin |
| `typography.families` | `design-token-group` | Evet | `00-design-system/tokens/typography.json:3` | `rtl_persian_arabic` (`Vazirmatn, IRANSansX`), `ltr_latin_cyrillic` (`Inter, Plus Jakarta Sans`), `ltr_cjk` (`Noto Sans SC`) |
| `ui-task` | `issue-form` | Evet | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | RTL varsayılanlı yapılandırılmış UI/UX görev formu |
| `design-system-update` | `issue-form` | Evet | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | Belirteç ve bileşen güncelleme öneri formu |
| `TEMPLATE-contributor` | `json-schema-template` | Evet | `05-contributors/TEMPLATE-contributor.json:1` | Doğrulanmış Metarang Vatandaş tasarımcı profil şeması (`HM-0000000`) |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | Birleşik `ci-actions@v2` yönetişim, auto-ci, güvenlik ve AI Spec kapıları |

---

## 4. Tasarım Belirteci Matrisi, WCAG 2.1 Denetimi ve Tüketim Sözleşmesi

### 4.1 Doğrulanmış W3C DTCG Renk Belirteçleri ve WCAG 2.1 Kontrast Denetimi

| Belirteç Yolu | Karanlık Mod Tabanı (`#090D16`, `base_standard: true`) | Karanlık Kontrast | Aydınlık Mod (`#F8FAFC`) | Aydınlık Kontrast |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1` (Yalnızca büyük metin; `MR-UI-03` düzeltmesi) |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1` (AA BAŞARISIZ; `MR-UI-03` düzeltmesi)** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1` (Yalnızca büyük metin; `MR-UI-03` düzeltmesi) |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1` (AA BAŞARISIZ; `MR-UI-03` düzeltmesi)** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1` (Yalnızca büyük metin; `MR-UI-03` düzeltmesi) |

### 4.2 Referans CSS Özel Özellikleri Deseni (Karanlık Mod + RTL `fa-IR` Tabanı → Aydınlık / LTR)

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

> **Depolar Arası Sözleşme Yol Haritası (`MR-UI-02`):** `ui-ux` bugün `package.json`, Style Dictionary derlemesi veya Tailwind v4 `@theme` ön ayarı olmadan ham DTCG JSON sunar. `MR-UI-02`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web` ve `faqhub-web` için `@world-of-metarang/ui-tokens` paketini yayınlayacaktır.

---

## 5. Kesin Yerel Doğrulama ve DesignOps İnceleme Komutları

`ui-ux` şu anda npm betiği veya test dosyası içermez; tüm W3C DTCG JSON belirteçleri, katılımcı şemaları ve LF satır sonları şu komutlarla doğrulanır:

```bash
# 1. Tüm W3C DTCG tasarım belirteçlerini ve katılımcı şablonunu doğrulayın
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# 2. 3B varlıklar (.glb, .fbx) için Git LFS izlemesini doğrulayın
cat .gitattributes

# 3. Tüm metin/JSON/YAML/Markdown dosyalarında kesin LF satır sonlarını kontrol edin
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

---

## 6. Ortam, Varlık Politikası ve Yapılandırma Matrisi

| Politika / Parametre | Doğrulanmış Değer / Standart | Kapsam | Notlar |
| :--- | :--- | :--- | :--- |
| **Birincil Arayüz Tabanı** | **Karanlık Mod (`#090D16`) + Farsça RTL (`fa-IR`)** | 6 Web Uygulaması + 3B/VR | `colors-dark.json` `"base_standard": true`; `ui-task.yml` RTL varsayılanı |
| **İkincil Tema ve Diller** | Aydınlık Mod (`#F8FAFC`) · `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | Tüm Tüketiciler | `MR-UI-03` ile `ja-JP` (`Noto Sans JP`) eklenir |
| **İzin Verilen Formatlar** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | Tasarım Çıktıları | Küçük harf `kebab-case` adlandırma zorunludur |
| **Boyut ve Git LFS Politikası** | `<= 5 MB` (2B/belge); `.glb`, `.fbx` ve `> 10 MB` için zorunlu Git LFS | `.gitattributes` | Raster yakalamalar için LFS/WebP kuralı (`MR-UI-05`) |
| **DesignOps İş Akışları** | `.github/workflows/metarang-core.yml` etkin (`pr-guard.yml` ve `issue-scaffold.yml` beklemede) | `.github/workflows/` | Eksik iş akışları P0 `MR-UI-01` olarak izlenir |
| **Ortam Değişkenleri** | Gerekli değil (`0` ortam değişkeni) | Tüm Depo | Saf bildirimli belirteç ve varlık deposu |

---

## 7. `ci-actions@v2` Dörtlü Zorunlu Kalite Kapısı (Zero-Override)

`main` veya `staging` dalını hedefleyen her Pull Request `.github/workflows/metarang-core.yml` üzerinden `WORLD-OF-METARANG/ci-actions@v2` kapılarından geçer:

1. **`governance` (`reusable-pr-governance.yml@v2`):** Conventional Commit başlığı, `Task-UID`, `Citizen-ID`, DCO `Signed-off-by` imzaları (`git commit -s`), bağlı issue kapanışı ve işaretli DCO/Lisans kutularını zorunlu kılar.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`):** `00-design-system/tokens/`, `05-contributors/` ve `.github/ISSUE_TEMPLATE/` içindeki JSON/YAML bütünlüğünü doğrular.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Gitleaks, Semgrep SAST, Trivy, kesin LF satır sonu ve 40 karakterlik Commit SHA sabitlemesini satır içi istisna olmaksızın uygular.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** PR kabul kriterlerini, çift dilli `docs/tasks/<TASK-UID>/README.md` belgesini ve 7 dilli tutarlılığı bağlı alt issue üzerinden doğrular.

> **Kayıtlı Temel CI ve DesignOps Borcu (`MR-UI-01`):** `origin/main` üzerinde `pr-guard.yml` ve `issue-scaffold.yml` eksiktir, kökte yetim `scaffold_result.json` bulunmaktadır ve `metarang-core.yml:37` `ai-spec-gate.needs` içine `security-gate` eklememiştir — tümü P0 `MR-UI-01` paketinde planlanmıştır.

---

## 8. `task-hub` Issue-First İş Akışı, XP Atfı ve 5 Yönetişim Kasası

Tüm UI/UX ve Tasarım Sistemi katkıları **Metarang Açık Kaynak Metaverse** issue-first akışını izler:

1. Dal göndermeden önce `WORLD-OF-METARANG/task-hub` içindeki dalga görevini (Epik `#97` / Dalga `#101`, `MR-README-02-WAVE2`) doğrulayın ve depo alt görevini (`WORLD-OF-METARANG/ui-ux#<num>`) GitHub Sub-Issues API ile bağlayın.
2. Her commit'i `git commit -s` ile imzalayın, çift dilli `docs/tasks/<TASK-UID>/README.md` ekleyin ve 4 bölümlü çift dilli PR şablonunu (`Task-UID`, `Citizen-ID`, `Parent Hub Issue`, `Closes WORLD-OF-METARANG/ui-ux#<num>`) eksiksiz doldurun.
3. Onaylanan tasarım ve belirteç katkıları `WORLD-OF-METARANG/task-hub` uluslararası açık kaynak özgeçmiş ve **XP Equity** defterine otomatik işlenir.

### Eşitlenmiş 5 Yönetişim Kasası Bağlantıları (`AUDIT-v2026.12.19-R3`)
- **Kasa 1 (`audit-engine`):** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` ve `technical-analysis.json` (`schema_version: 2.3.0`)
- **Kasa 2 (`code-graph`):** `snapshots/repos/ui-ux.symbols.json`
- **Kasa 3 (`repo-topology`):** `topology/agents-guides/ui-ux.GEMINI.md`
- **Kasa 4 (`executive-specs`):** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **Kasa 5 (`metarang-media`):** `geo-dossiers/ui-ux.md`

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Canlı Yönetişim, Çapraz Depo Topolojisi ve Master Sheet Grafiği

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Resmî Rol ve Mimari Katman:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **GOV-STAGE-11 Teslimat Hattı:** Standart yönetişim kapılı `PR -> main` (`dokploy_stage_enabled: false`)
- **Yönetişim Kontrol Düzlemi Depoları:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Yaşayan Anayasa `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Üst Akış Sağlayıcılar:** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Alt Akış Tüketiciler (`LOCKSTEP` Eşleri):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **Kataloglanmış Çekirdek Algoritmalar (`GOV-ALGO-10`):** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [Merkezî Kayıt Defteri](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Canlı 10 Sekmeli Master Google Sheet (Herkese Açık Yorumcu Bağlantıları):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
