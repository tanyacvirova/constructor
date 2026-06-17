# ExportTables — формат скачиваемых таблиц

## 1. Режимы экспорта

| Mode | UI label | Содержимое |
|------|----------|------------|
| **slice** | Скачать текущий фрагмент | Текущие фильтры: format, все активные срезы, выбранные регионы. Без фоновых линий. |
| **indicator** | Скачать показатель целиком | Все регионы × все форматы × все комбинации срезов для **одного** показателя. |
| **all** | Скачать все показатели | Все показатели проблемы, все срезы, все регионы. |

### Форматы файлов

| Format | MIME | Notes |
|--------|------|-------|
| **CSV** | `text/csv; charset=utf-8` | UTF-8 **с BOM** |
| **XLSX** | `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` | Листы: `data`, `meta` |
| **Parquet** | `application/vnd.apache.parquet` | Такая же схема колонок, как для csv |

---

## 2. Общие правила

- Delimiter CSV: `,`; decimal: `.`
- Filename:
  - slice: `{problemSlug}_{indicatorSlug}_slice_{YYYYMMDD}.{ext}`
  - indicator: `{problemSlug}_{indicatorSlug}_full_{YYYYMMDD}.{ext}`
  - all: `{problemSlug}_all_indicators_{YYYYMMDD}.{ext}`

---

## 3. Column schema (slice / indicator)

### 3.1 Fixed columns

| Column | Type | Example |
|--------|------|---------|
| `problem_slug` | string | `hiv` |
| `indicator_slug` | string | `hiv-new-cases` |
| `indicator_title` | string | `Новые случаи ВИЧ в России` |
| `region_id` | string | `10000000` |
| `region_name` | string | `Амурская обл.` |
| `is_russia_total` | boolean | `false` |
| `year` | integer | `2020` |
| `format` | string | `per_100k` |
| `format_label` | string | `На 100 тыс. населения` |
| `value` | number \| empty | `88.1` |
| `unit` | string | `человек на 100 тыс. населения` |
| `is_missing` | boolean | `false` |

### 3.2 Cross-section columns (dynamic)

For each `crossSection.id` in indicator config:

| Column | Example |
|--------|---------|
| `source` | `minzdrav` |
| `source_label` | `Минздрав` |
| `sex` | `all` |
| `sex_label` | `Все` |

Pattern: `{id}` + `{id}_label`.

### 3.3 Meta (XLSX sheet `meta` / JSON sidecar for Parquet)

| Key | Example |
|-----|---------|
| `exported_at` | `2025-06-03T12:00:00Z` |
| `export_mode` | `slice` |
| `filters_applied` | `{"format":"per_100k","regions":["RU","AMU"],…}` |
| `official_name` | from indicator |
| `notes` | from indicator |
| `data_version` | `2024-03-15` |