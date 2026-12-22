<!-- METARANG-7LANG-HEADER-START -->
<!-- METARANG-DOC-REV: 2026-12-20T20:32:07Z | 38295255d1cf -->
<div dir="ltr" lang="ru-RU" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <meta itemprop="name" content="WORLD-OF-METARANG / ui-ux" />
  <meta itemprop="codeRepository" content="https://github.com/WORLD-OF-METARANG/ui-ux" />
  <meta itemprop="programmingLanguage" content="W3C Design Tokens JSON (DTCG), GitHub Actions YAML, Markdown" />
  <meta itemprop="license" content="https://www.gnu.org/licenses/agpl-3.0" />
  <meta itemprop="version" content="AUDIT-v2026.12.19-R3" />
  <meta itemprop="inLanguage" content="ru-RU" />

![Audit Version](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-audit-version.svg) ![40-Repo Readiness](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-stability.svg) ![8 Operational Flows](https://raw.githubusercontent.com/WORLD-OF-METARANG/audit-engine/main/badges/org-operational-flows.svg)

**Официальные языки (7/7):** [English](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/README.md) · [فارسی](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.fa.md) · [العربية](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ar.md) · [Русский](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ru.md) · [简体中文](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.zh.md) · [Türkçe](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.tr.md) · [日本語](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/docs/i18n/README.ja.md)

> **Архитектурная роль (`ui-ux-design-systems` · `REPO-018`):** Официальная дизайн-система, реестр дизайн-токенов W3C DTCG (основной эталонный стандарт — **Dark Mode + RTL персидский `fa-IR`**), архив спецификаций 3D/VR HUD и центр управления DesignOps для всех 6 веб-фронтендов и 3D/VR-клиентов **Метавселенной Метаранг** (`WORLD-OF-METARANG`).
<!-- METARANG-7LANG-HEADER-END -->

# WORLD-OF-METARANG / `ui-ux` (`REPO-018`)

Официальная открытая **UI/UX-архитектура, реестр дизайн-токенов W3C и хаб спецификаций DesignOps** (`GNU AGPL-3.0-only`) для 40-репозиторной 3D-метавселенной **Метавселенная Метаранг**. Канонический визуальный стандарт Метаранга закрепляет **Тёмную тему (`#090D16`, `colors-dark.json` с `base_standard: true`) + RTL персидский (`fa-IR`, `Vazirmatn`/`IRANSansX`)** в качестве основного эталона, обеспечивая чистое переключение на **Светлую тему (`#F8FAFC`)**, **арабский RTL (`ar-SA`)** и **международные LTR-локали (`en-US`, `ru-RU`, `zh-CN`, `tr-TR`, `ja-JP`)** для Web (`metarang.com`, `world.metarang.com`), Mobile, Unity WebGL 3D и VR-гарнитур.

---

## 1. Архитектурная роль и четырёхмерная таксономия управления (4D Taxonomy)

Репозиторий `WORLD-OF-METARANG/ui-ux` (`REPO-018`) определяет визуальные токены (`00-design-system/tokens/`), структурированные YAML-формы дизайн-задач (`.github/ISSUE_TEMPLATE/`), ссылки на мастер-файлы Figma и версионируемую иерархию ассетов (`01-external-index/`, `02-internal-index/`, `03-3d-environments/`, `04-community-concepts/`, `05-contributors/`) для `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web` и `world-3d-client`. Все показатели сверены с базовым коммитом `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`AUDIT-v2026.12.19-R3`).

| Измерение управления | Подтверждённое значение | Источник доказательств |
| :--- | :--- | :--- |
| **ID и слаг репозитория** | `REPO-018` · `WORLD-OF-METARANG/ui-ux` | `audit-engine/catalog/index-40-repos.json` |
| **Лицензия и владелец** | `GNU AGPL-3.0-only` · `@hosseinqadiri` (`HM-2000001`) | `LICENSE`, `.github/CODEOWNERS` |
| **Научная ветвь** | `ui-ux-design-systems` (`stage4-ui-i18n`, волна `MR-README-02-WAVE2`) | `technical-analysis.json` (`2.3.0`) |
| **Плоскость исполнения** | `Web-Portal-SSR-SPA` · `design-tokens-and-designops-registry` | Аудит структуры и токенов |
| **Критичность и готовность** | `Tier-2-Core-Domain` · **`88%`** (`AUDIT-v2026.12.19-R3`) | `FORENSIC_DOSSIER.md` |
| **Базовый коммит SHA** | `83a0c9e74d475974c7270535ecc4d067c0ca9e25` (`origin/main`) | `git rev-parse origin/main` |
| **Объём репозитория** | `218` файлов (`107` PNG + `12` JPG = `13,07 МБ`, `53` MD, `27` `.gitkeep`, `6` YML, `5` JSON, `0` `.pyc`) · `358` строк токенов/конфигов/воркфлоу | Детерминированный Git-аудит |
| **Символы и тесты** | **`11`** проиндексированных символов · **`0`** автотестов / `0` npm-скриптов сборки токенов (запланировано в `MR-UI-02` и `MR-UI-03`) | `ui-ux.symbols.json` |
| **Атомарно связанные узлы** | `i18n-engine`, `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web`, `faqhub-web`, `world-3d-client`, `ci-actions`, `task-hub` | Аудит потребителей |

---

## 2. Межрепозиторная архитектура и диаграммы DesignOps

### 2.1 Архитектура дизайн-токенов и потребления фронтендами

```mermaid
flowchart LR
    FIGMA["Официальные мастер-файлы Figma<br/>Внешний · Внутренний · 3D/VR"] --> TOK["00-design-system/tokens/<br/>colors-dark.json (Основной эталон)<br/>colors-light.json · typography.json"]
    I18N["WORLD-OF-METARANG/i18n-engine<br/>7 локалей · базовый fa-IR RTL"] --> TOK
    TOK --> EXT["01-external-index/<br/>metarang.com → web-nextjs"]
    TOK --> INT["02-internal-index/<br/>world.metarang.com → app-reactjs"]
    TOK --> SPAT["03-3d-environments/<br/>WebGL Desktop/Mobile · VR → world-3d-client"]
    TOK --> APPS["Веб-порталы экосистемы<br/>sso-web · admin-panel<br/>shop-3d-web · faqhub-web"]
```

### 2.2 Целевой Issue-First цикл DesignOps и поток эталонной темы

```mermaid
sequenceDiagram
    autonumber
    participant Designer as UI/UX дизайнер / Архитектор
    participant Issue as Формы задач GitHub (ui-task.yml)
    participant Ops as Автоматизация DesignOps (MR-UI-01)
    participant Tokens as 00-design-system/tokens (Эталон Dark+RTL)
    participant CI as ci-actions@v2 (4 обязательных шлюза)
    participant Consumers as 6 веб-фронтендов + 3D-клиент

    Designer->>Issue: Создание структурированной задачи UI-TASK (базовый Dark+RTL fa-IR, опционально Light/LTR)
    Issue->>Ops: Скаффолдинг <category>/<platform>/<theme>/<dir>/<slug>/<lang>/README.md
    Designer->>Tokens: Согласование W3C DTCG dark/light токенов и типографики 7 языков
    Designer->>CI: Открытие PR (Task-UID + Citizen-ID + Figma URL + DCO -s)
    CI-->>Designer: Проверка governance + auto-ci + security-gate + ai-spec-gate
    Tokens-->>Consumers: Публикация контрактов токенов Dark+RTL и Light/LTR (MR-UI-02)
```

---

## 3. Анатомия репозитория, мастер-файлы Figma и таблица символов токенов

### 3.1 Официальные мастер-файлы Figma
| Слой продукта | Целевая поверхность / потребитель | Ссылка на мастер-файл Figma |
| :--- | :--- | :--- |
| **Внешний индекс (External Index)** | `metarang.com` (`web-nextjs`) | [Мастер-файл Figma внешнего индекса](https://www.figma.com/design/qyvJ4Sjw4h5gRIrE9KotBY/ui-next?node-id=1863-759&p=f&t=ZhzzROkrsum2bANV-0) |
| **Внутренний индекс (Internal Index)** | `world.metarang.com` (`app-reactjs`) | [Мастер-файл Figma внутреннего индекса](https://www.figma.com/design/lHgvuzgJhUFACNpMBJK0jI/ui?node-id=34-1989&p=f&t=eTHiDSZ99JfQoJ9T-0) |
| **3D-среды (WebGL & VR)** | Пространственный HUD (`world-3d-client` и VR) | [Мастер-файл Figma 3D-сред](https://www.figma.com/design/Rs8cdjPco3ovjPHFyxZPuC/3d-scien?node-id=2309-2&p=f&t=HWmizeDXyRz7sBW7-0) |

### 3.2 Иерархия каталогов и подтверждённое покрытие ассетов (`AUDIT-v2026.12.19-R3`)
Детерминированный путь ассетов: `<category>/<platform>/<theme>/<direction>/<slug>/<lang>/README.md`
- `00-design-system/tokens/` — `colors-dark.json` (`10` токенов, `base_standard: true`), `colors-light.json` (`10` токенов), `typography.json` (`3` семейства шрифтов) и `CHANGELOG.md` (`components/`, `foundations/`, `icons-and-assets/` пока пустые `.gitkeep` — запланировано в `MR-UI-02`/`MR-UI-05`).
- `01-external-index/` и `02-internal-index/` — Каталоги платформ (`web-desktop`, `web-mobile`) по `{dark,light}/{rtl,ltr}` (пока `.gitkeep`; наполнение запланировано в `MR-UI-04`).
- `03-3d-environments/` — `web-desktop`, `web-mobile` и `vr-headset` (`avatar-selection-screen`, `post-avatar-inworld-hud`, `ui-studio-hud-customizer`). Факт аудита (`SEC-UI-02`): все `119/119` изображений (`13,07 МБ`) находятся только в `light/ltr/.../en/`, а в эталонном `dark/rtl/fa` — `0/119` ассетов (исправление в `MR-UI-04`).
- `04-community-concepts/` и `05-contributors/TEMPLATE-contributor.json` — Концепты сообщества и схема профиля гражданина-дизайнера (`HM-xxxx`).
- `.github/` — `workflows/metarang-core.yml`, `CODEOWNERS`, `PULL_REQUEST_TEMPLATE.md` и 4 YAML-формы задач (`ui-task.yml`, `design-system-update.yml`, `design-bug.yml`, `ux-improvement.yml`, `ISSUE-STANDARD.md`).

### 3.3 Полная таблица проиндексированных символов (`code-graph/snapshots/repos/ui-ux.symbols.json`)

| Имя символа | Тип | Экспорт | Файл и строка | Роль / Контракт |
| :--- | :--- | :---: | :--- | :--- |
| `color.brand (dark)` | `design-token-group` | Да | `00-design-system/tokens/colors-dark.json:5` | Бренд-палитра базовой тёмной темы (`#00D2FF`, `#38BDF8`, `#14B8A6`, `#4C1D95`, `#F3E5AB`) |
| `color.surface (dark)` | `design-token-group` | Да | `00-design-system/tokens/colors-dark.json:12` | Основной фон `#090D16`, стеклянная карточка `rgba(17,25,40,0.75)` и граница |
| `color.text (dark)` | `design-token-group` | Да | `00-design-system/tokens/colors-dark.json:17` | Основной текст `#F8FAFC` (`18.57:1`) и вторичный `#94A3B8` (`7.58:1`) |
| `color.brand (light)` | `design-token-group` | Да | `00-design-system/tokens/colors-light.json:5` | Бренд-палитра светлой темы (`#0284C7`, `#0EA5E9`, `#0D9488`, `#5B21B6`, `#D97706`) |
| `color.surface (light)` | `design-token-group` | Да | `00-design-system/tokens/colors-light.json:12` | Фон `#F8FAFC`, стеклянная карточка `rgba(255,255,255,0.80)` и граница |
| `color.text (light)` | `design-token-group` | Да | `00-design-system/tokens/colors-light.json:17` | Основной текст `#0F172A` (`17.06:1`) и вторичный `#475569` (`7.24:1`) |
| `typography.families` | `design-token-group` | Да | `00-design-system/tokens/typography.json:3` | `rtl_persian_arabic` (`Vazirmatn, IRANSansX`), `ltr_latin_cyrillic` (`Inter, Plus Jakarta Sans`), `ltr_cjk` (`Noto Sans SC`) |
| `ui-task` | `issue-form` | Да | `.github/ISSUE_TEMPLATE/ui-task.yml:1` | Структурированная форма UI/UX-задачи с RTL по умолчанию |
| `design-system-update` | `issue-form` | Да | `.github/ISSUE_TEMPLATE/design-system-update.yml:1` | Форма обновления токенов и компонентов дизайн-системы |
| `TEMPLATE-contributor` | `json-schema-template` | Да | `05-contributors/TEMPLATE-contributor.json:1` | Шаблон профиля дизайнера-гражданина (`HM-0000000`) |
| `MetaRang Unified Governance & CI` | `workflow` | CI | `.github/workflows/metarang-core.yml:1` | Единые шлюзы `ci-actions@v2` (governance, auto-ci, security, ai-spec) |

---

## 4. Матрица дизайн-токенов, аудит контрастности WCAG 2.1 и контракт потребления

### 4.1 Подтверждённый аудит контрастности WCAG 2.1 для W3C DTCG токенов

| Путь токена | Тёмная тема (эталон `#090D16`, `base_standard: true`) | Контраст (Dark) | Светлая тема (`#F8FAFC`) | Контраст (Light) |
| :--- | :--- | :---: | :--- | :---: |
| `color.text.primary` | `#F8FAFC` | **`18.57:1` (AAA)** | `#0F172A` | **`17.06:1` (AAA)** |
| `color.text.secondary` | `#94A3B8` | **`7.58:1` (AAA)** | `#475569` | **`7.24:1` (AAA)** |
| `color.brand.cyan` | `#00D2FF` | **`10.79:1` (AAA)** | `#0284C7` | `3.91:1` (только крупный текст; правка в `MR-UI-03`) |
| `color.brand.sky` | `#38BDF8` | **`9.07:1` (AAA)** | `#0EA5E9` | **`2.65:1` (ПРОВАЛ AA; правка в `MR-UI-03`)** |
| `color.brand.turquoise` | `#14B8A6` | **`7.81:1` (AAA)** | `#0D9488` | `3.58:1` (только крупный текст; правка в `MR-UI-03`) |
| `color.brand.deep_purple` | `#4C1D95` | **`1.77:1` (ПРОВАЛ AA; правка в `MR-UI-03`)** | `#5B21B6` | **`8.59:1` (AAA)** |
| `color.brand.champagne_gold` | `#F3E5AB` | **`15.37:1` (AAA)** | `#D97706` | `3.04:1` (только крупный текст; правка в `MR-UI-03`) |

### 4.2 Эталонный шаблон CSS-переменных (Dark Mode + RTL `fa-IR` → Light / LTR)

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

> **Дорожная карта межрепозиторного контракта (`MR-UI-02`):** Сейчас `ui-ux` содержит сырые DTCG JSON без `package.json`, Style Dictionary и пресета Tailwind v4. Задача `MR-UI-02` выпустит `@world-of-metarang/ui-tokens` для детерминированного подключения в `web-nextjs`, `app-reactjs`, `sso-web`, `admin-panel`, `shop-3d-web` и `faqhub-web`.

---

## 5. Точные команды локальной валидации и проверки DesignOps

В `ui-ux` пока отсутствуют npm-скрипты и автотесты; проверка JSON-токенов W3C DTCG, схем контрибьюторов и окончаний строк LF выполняется командами:

```bash
# 1. Проверить синтаксис всех W3C DTCG токенов и шаблона контрибьютора
python3 -m json.tool 00-design-system/tokens/colors-dark.json > /dev/null
python3 -m json.tool 00-design-system/tokens/colors-light.json > /dev/null
python3 -m json.tool 00-design-system/tokens/typography.json > /dev/null
python3 -m json.tool 05-contributors/TEMPLATE-contributor.json > /dev/null

# 2. Проверить правила Git LFS для 3D-ассетов (.glb, .fbx)
cat .gitattributes

# 3. Проверить строгие окончания строк LF во всех текстовых/JSON/YAML/Markdown файлах
! grep -rn $'\r' 00-design-system/ .github/ README.md CONTRIBUTING.md
```

---

## 6. Матрица среды, политики ассетов и конфигурации

| Политика / Параметр | Подтверждённый стандарт | Область | Примечания |
| :--- | :--- | :--- | :--- |
| **Основной UI-эталон** | **Тёмная тема (`#090D16`) + RTL персидский (`fa-IR`)** | 6 веб-приложений + 3D/VR | `base_standard: true` в `colors-dark.json`; RTL по умолчанию в `ui-task.yml` |
| **Вторичные темы и языки** | Светлая тема (`#F8FAFC`) · `ar-SA` (RTL) · `en, ru, zh, tr, ja` (LTR) | Все потребители | Добавление `ja-JP` (`Noto Sans JP`) в `MR-UI-03` |
| **Разрешённые форматы** | `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`, `.pdf`, `.json`, `.glb`, `.fbx`, `.md` | Артефакты дизайна | Строго нижний регистр `kebab-case` |
| **Лимиты размера и Git LFS** | `<= 5 МБ` (2D/документы); обязательный Git LFS для `.glb`, `.fbx` и `> 10 МБ` | `.gitattributes` | Расширение LFS/WebP на растровые файлы в `MR-UI-05` |
| **Воркфлоу DesignOps** | Активен `.github/workflows/metarang-core.yml` (`pr-guard.yml` и `issue-scaffold.yml` отсутствуют) | `.github/workflows/` | Внедрение недостающих воркфлоу запланировано как P0 (`MR-UI-01`) |
| **Переменные окружения** | Не требуются (`0` переменных) | Весь репозиторий | Декларативный репозиторий токенов и ассетов |

---

## 7. Четыре обязательных шлюза `ci-actions@v2` (Zero-Override)

Каждый Pull Request в `main` или `staging` проходит через `.github/workflows/metarang-core.yml` и `WORLD-OF-METARANG/ci-actions@v2`:

1. **`governance` (`reusable-pr-governance.yml@v2`):** Проверяет заголовок Conventional Commit, `Task-UID`, `Citizen-ID`, подписи DCO (`git commit -s`), ссылку на закрытие задачи и отметки DCO/лицензии.
2. **`auto-ci` (`reusable-auto-ci.yml@v2`):** Проверяет целостность JSON/YAML в `00-design-system/tokens/`, `05-contributors/` и `.github/ISSUE_TEMPLATE/`.
3. **`security-gate` (`reusable-security-gate.yml@v2`):** Выполняет Gitleaks, Semgrep SAST, Trivy, проверку LF и 40-символьного SHA-закрепления действий без встроенных исключений.
4. **`ai-spec-gate` (`reusable-ai-spec-gate.yml@v2`):** Проверяет критерии приёмки PR, двуязычный `docs/tasks/<TASK-UID>/README.md` и паритет 7 языков по связанной подзадаче.

> **Зафиксированный базовый долг CI и DesignOps (`MR-UI-01`):** Файлы `pr-guard.yml` и `issue-scaffold.yml` отсутствуют в `origin/main`, в корне остался `scaffold_result.json`, а в `metarang-core.yml:37` `ai-spec-gate.needs` не включает `security-gate` — всё запланировано в пакете P0 `MR-UI-01`.

---

## 8. Issue-First процесс `task-hub`, начисление XP и 5 хранилищ управления

Все вклады в UI/UX и дизайн-систему подчиняются единому процессу **Метавселенной Метаранг**:

1. До отправки ветки сверьтесь с задачей волны в `WORLD-OF-METARANG/task-hub` (эпик `#97` / волна `#101` для `MR-README-02-WAVE2`) и привяжите подзадачу (`WORLD-OF-METARANG/ui-ux#<num>`) через GitHub Sub-Issues API.
2. Подписывайте каждый коммит (`git commit -s`), добавляйте двуязычный `docs/tasks/<TASK-UID>/README.md` и заполняйте 4-секционный шаблон PR (`Task-UID`, `Citizen-ID`, `Parent Hub Issue`, `Closes WORLD-OF-METARANG/ui-ux#<num>`).
3. Подтверждённые вклады автоматически приносят **XP Equity** в `WORLD-OF-METARANG/task-hub` для международного open-source резюме.

### Синхронизированные ссылки на 5 хранилищ управления (`AUDIT-v2026.12.19-R3`)
- **Хранилище 1 (`audit-engine`):** `catalog/ui-ux-design-systems/ui-ux/FORENSIC_DOSSIER.md` и `technical-analysis.json` (`schema_version: 2.3.0`)
- **Хранилище 2 (`code-graph`):** `snapshots/repos/ui-ux.symbols.json`
- **Хранилище 3 (`repo-topology`):** `topology/agents-guides/ui-ux.GEMINI.md`
- **Хранилище 4 (`executive-specs`):** `architecture/dossiers/ui-ux-design-systems/ui-ux-charter.md`
- **Хранилище 5 (`metarang-media`):** `geo-dossiers/ui-ux.md`

</div>

---

<!-- METARANG-GOV-GRAPH:START -->
## Живой граф управления, межрепозиторной топологии и Master Sheet

![GOV-STAGE-11](https://img.shields.io/badge/Governance-PR_%E2%86%92_main_(ci--actions%40v2)-10b981)

- **Каноническая роль и слой:** `ui-ux` · `ui-ux` / `ui-ux-design-systems` (`ci_profile: design-system`) — Dark-Mode & fa-IR RTL WCAG 2.1 AA design tokens, Figma specs & component kits | سامانه طراحی، توکن‌های رنگ WCAG 2.1 AA و رابط کاربری تاریک/RTL متارنگ
- **Маршрут доставки GOV-STAGE-11:** Стандартный защищённый `PR -> main` (`dokploy_stage_enabled: false`)
- **Репозитории плоскости управления:** [`.github`](https://github.com/WORLD-OF-METARANG/.github) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub) · [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`executive-specs`](https://github.com/WORLD-OF-METARANG/executive-specs) · [`repo-topology`](https://github.com/WORLD-OF-METARANG/repo-topology) · [`code-graph`](https://github.com/WORLD-OF-METARANG/code-graph) · [`audit-engine`](https://github.com/WORLD-OF-METARANG/audit-engine) · [`ai-mcp-server`](https://github.com/WORLD-OF-METARANG/ai-mcp-server) · [`github-bale-router`](https://github.com/WORLD-OF-METARANG/github-bale-router) · [`core-algorithms`](https://github.com/WORLD-OF-METARANG/core-algorithms) · [Живая Конституция `v2.3.0`](https://github.com/WORLD-OF-METARANG/executive-specs/blob/main/constitution/governance-constitution.json)
- **Поставщики вверх по потоку (Upstream):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions)
- **Потребители вниз по потоку (`LOCKSTEP`):** [`ci-actions`](https://github.com/WORLD-OF-METARANG/ci-actions) · [`task-hub`](https://github.com/WORLD-OF-METARANG/task-hub)
- **Каталогизированные алгоритмы ядра (`GOV-ALGO-10`):** [`ALG-SEC-11`](https://github.com/WORLD-OF-METARANG/ui-ux/blob/main/00-design-system/tokens/colors-dark.json#L3-L3) (base_standard) · [Центральный реестр](https://github.com/WORLD-OF-METARANG/core-algorithms/blob/main/catalog/algorithms-registry.json)
- **Единая таблица Master Google Sheet (10 вкладок, публичные ссылки):** [1. `Discussions_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1003#gid=1003) · [2. `Repo_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=0#gid=0) · [3. `Issues_Queue`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1002#gid=1002) · [4. `Dashboard_Summary`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1001#gid=1001) · [5. `Repo_Readmes_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=656180027#gid=656180027) · [6. `Org_Audit_Snapshots`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1005#gid=1005) · [7. `Contributors_Master`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=483767247#gid=483767247) · [8. `Forensic_Bugs_Tracker`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=491700838#gid=491700838) · [9. `Historical_Tasks_Catalog`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=25717900#gid=25717900) · [10. `Core_Algorithms_Registry`](https://docs.google.com/spreadsheets/d/1kl5UEoJtUgxh6dbB0bJGO4TcqtfdxfSO4j-r-L9JrFk/edit?usp=sharing&gid=1804485187#gid=1804485187)
<!-- METARANG-GOV-GRAPH:END -->
