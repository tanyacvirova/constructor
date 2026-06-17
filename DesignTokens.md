# DesignTokens — дизайн-токены конструктора показателей

## 1. Базовые цвета

| Token | Value | Назначение |
|-------|-----|------------|
| `color.background.page` | `#FFFFFF` | Фон страницы |
| `color.background.chart` | `#FFFFFF` | Область графика |
| `color.background.constructorFrame` | `rgba(16,17,30,0.15)` | Серая рамка блока |
| `color.text.primary` | `#10111E` | Заголовки, значения фильтров |
| `color.text.secondary` | `rgba(16,17,30,0.4)` | Подписи фильтров, отметки на осях, неактивные элементы, footer |
| `color.text.copyright` | `#FF6A3D` | Копирайт со ссылкой на проект в footer |
| `color.grid.line` | `#EFEFEF` | Gridlines |
| `color.grid.axis` | `#10111E` | Горизонтальная ось в 0 |

## 2. Цвета и параметры линий регионов на графике

| Token | Value | Назначение |
|-------|-------|-------|
| `color.regions.russiaTotal.color` | `#10111E` | RU |
| `color.regions.russiaTotal.strokeWidth` | `2px` | |
| `color.regions.foregroundStrokeWidth` | `2px` | Выбранные субъекты |
| `color.regions.background.color` | `#8A8E98` | Фоновые линии |
| `color.regions.background.strokeWidth` | `1.5px` | |
| `color.regions.background.opacity` | `0.3` | |
| `color.regions.missingSegment.dashArray` | `4 4` | Пропуски в данных |

**Палитра: 8 цветов**

```
#FF6A3D  — ToBePrecise
#69A474  — Green
#8388CC  — Purple
#1AB3B3  — Baltic
#AF8A67  — Maple
#5D5F88  — Purple Dark
#438CAD  — Deepwave
#FFD991  — Pastel Yellow
```

## 3. Оси и дополнительные элементы

`tickSize: 0` // don’t draw ticks
`tickPadding: 5px` // space between the tick vector and its label
`labelAnchor: "center"` // draw labels against grid lines
`curve: "linear"` // line curve method, straight line segments
`crosshairY: {color: #10111E, strokeWidth: 2px, strokeDasharray: "4,4"}` // vertical line behind the tooltip on hover
