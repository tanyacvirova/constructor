# Dataset schema — спецификация и примеры

## 1. Модель данных

```
┌─────────────────────┐
│  indicator (config) │  ← title, defaults, cross-sections, help popup, footnotes
└──────────┬──────────┘
           │
┌──────────▼──────────┐     ┌─────────────────────┐
│  regions (registry) │     │  facts (long table) │
│  RU + 85 subjects   │     │  region×year×format │
└─────────────────────┘     │  × cross-sections   │
                            └─────────────────────┘
```

**Facts — long format.** Одна строка = одно наблюдение.

---

## 2. Indicator config — ключевые поля

| Поле | Тип | Пример | Назначение |
|------|-----|--------|------------|
| `slug` | string | `hiv-new-cases` | URL, идентификатор |
| `title.ru` | string | `Новые случаи ВИЧ в России` | Заголовок |
| `description.ru` | string | краткое пояснение | Для popup |
| `referenceUrl` | string | `https://…` | Ссылка на исследование в popup |
| `defaultFormat` | enum | `per_100k` | Формат на старте |
| `defaultRegions` | string[] | `["RU","AMU","BRY"]` | **Дефолтный набор**, включая `RU` если нужно |
| `crossSections[]` | array | см. ниже | Упорядоченный список срезов |
| `defaultCrossSectionValues` | map | `{ "source": "minzdrav" }` | Стартовые значения **каждого** среза |
| `officialName`, `notes` | string | текст | Блок «Примечания» |
| `missingDataNote` | string | «Пунктиром отмечены…» | Автоматические добавляется к примечанию, если есть null в facts |

### Пример cross-sections

```json
{
  "crossSections": [
    {
      "id": "source",
      "label": { "ru": "Источник" },
      "column": "source",
      "order": 1,
      "defaultValue": "minzdrav",
      "allowMultiSelect": false
    },
    {
      "id": "sex",
      "label": { "ru": "Пол" },
      "column": "sex",
      "order": 2,
      "defaultValue": "all",
      "allowMultiSelect": false
    }
  ]
}
```


## 3. Region registry

| Поле | Обяз. | Пример |
|------|-------|--------|
| `id` | ✓ | `AMU` или `10000000` (OKATO/OKTMO) |
| `label.ru` | ✓ | `Амурская обл.`. Для алфавитной сортировки в фильтре и легенды на графике |
| `isRussiaTotal` | ✓ для RU | `true` только для агрегата РФ |

---

## 4. Fact rows

### Обязательные колонки

| Колонка | Тип | Пример |
|---------|-----|--------|
| `regionId` | string | `AMU` |
| `year` | integer | `2020` |
| `format` | enum | `per_100k` |
| `value` | number \| null | `88.1` |

### Cross-section колонки

По одной колонке на каждый элемент `crossSections[]`: `source`, `sex`, …