# URLConstructor — спецификация share-ссылок

Конструктор кодирует состояние в query string. Якорь ведёт на **конструктор** на странице проблемы, не на всю страницу.

---

## 1. Базовый формат

```
https://tochno.st/problems/hiv#constructor
  ?indicator=hiv-new-cases
  &format=per_100k
  &regions=RU,10000000,15000000,45000000
  &source=minzdrav
  &sex=all
  &background=1
```
---

## 2. Параметры

| Param | Тип | Default | Описание |
|-------|-----|---------|----------|
| `indicator` | slug | — | **Обязателен.** Slug показателя. |
| `format` | enum | `indicator.defaultFormat` | `absolute`, `per_100k`, `age_standardized` |
| `regions` | csv | `indicator.defaultRegions` | До **8** id, включая `RU`. Без дубликатов. |
| `{crossSectionId}` | string | default из config | По одному param на срез: `source`, `sex`, … |
| `background` | `0` \| `1` | `1` | Тоггл «Показывать регионы на фоне» |

### Правила парсинга

1. Неизвестный `format` → `indicator.defaultFormat`.
2. `regions` > 8 → обрезать до 8.
3. Дубликаты в `regions` → удалить дубликаты, сохранить порядок.
4. Невалидный region id → пропустить.
5. Невалидный `indicator` → показываем default состояние конструктора для этой проблемы (первый показатель в списке).
6. Неизвестное значение среза → default для этого среза.
7. Пропущенные параметры → defaults из indicator config.
8. Сортировка `regions` при canonicalization: **алфавит по `sortName`**, `RU` по общим правилам.

---

## 3. Примеры

### Cold load

```
/problems/hiv#constructor?indicator=hiv-new-cases
```

→ все defaults из `hiv-new-cases.indicator.json`.

---

### 3 региона + Россия + фон + 2 среза

```
?indicator=hiv-new-cases
&format=per_100k
&regions=RU,10000000,15000000,45000000
&source=minzdrav
&sex=all
&background=1
```

---

### Абсолютный формат, без RU, без фона

```
?indicator=hiv-new-cases
&format=absolute
&regions=10000000,15000000
&source=minzdrav
&background=0
```