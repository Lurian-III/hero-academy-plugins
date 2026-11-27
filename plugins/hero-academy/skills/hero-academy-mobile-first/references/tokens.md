# Hero Academy — Токены и нормализация под Mobile-First (`tokens.md`)

> Источник: аудит 28 экранов на странице `Hero academy: machine learning course` (`0:1`, файл `BuU4lbp5qJuwzi8q8SA4NX`).
> Все значения ниже — **единый канон без вилок («или»)**, полностью синхронизированный с `SKILL.md` и `keys.md`.

---

## 1. Статус Variables и стилей в Figma

- **Figma Variables:** `0` (пустая коллекция `Variable collection`, `VariableCollectionId:10:182`).
- **Paint Styles:** `36` локальных стилей созданы (ключи в `keys.md`), но на старых экранах привязано `< 1%` (9 из 929 заливок). Два стиля сломаны: `border/subtle` (`#FFFFFF 100%` вместо `10%`) и `text/muted` (`#A9ADAA` вместо `#A9AEAA`).
- **Text Styles:** `9` локальных стилей (`Inter`), все привязаны на desktop-экранах, но вся шкала desktop-размера — для mobile задавать значения из раздела 3.
- **Effect Styles:** `0` (эффекты задаются по таблице в разделе 6).

---

## 2. Цвета: каноническая таблица ролей (найдено → целевой токен)

| Семантическая роль | Найдено в макете (разнобой) | Чистое значение | Какой Paint Style привязать (`keys.md`) |
|---|---|---|---|
| `bg/base` | `#0E0E0E` (101) | **`#0E0E0E`** | `bg/base` (`5c1da4d7…`) |
| `bg/elevated` | `#121714` (8, без стиля) | **`#121714`** | *(стиля нет — задавать `#121714` вручную)* |
| `bg/surface` | `#1B211D` (62) | **`#1B211D`** | `bg/surface` (`fa885f08…`) |
| `bg/surface-alt` | `#2E332F` (15) | **`#2E332F`** | `neutral/700` (`d682f00b…`) |
| `accent/primary` | `#A8F5BE` (202) | **`#A8F5BE`** | `accent/mint` (`86e10f45…`) |
| `accent/secondary` | `#6FD28F` (16) | **`#6FD28F`** | `accent/mint-deep` (`c7e1d64f…`) |
| `accent/pressed` | `#4FB172` (5), `#3A8D59` (4), `#1B4A2D` (1) | **`#4FB172`** | `primary/600` (`e0ac355b…`) |
| `accent/glow` | `#5CF2A2` 18–25% (7), `#E9FFF0` (6) | **`#5CF2A2` 20%** | `accent/glow` (`a1af84f7…`) + opacity слоя `0.2` |
| `text/primary` | `#F5F5F5` (198) | **`#F5F5F5`** | `text/primary` (`aa7774b4…`) |
| `text/muted` | `#A9ADAA` (193), `#868B87` (1), `neutral/300` | **`#A9AEAA`** | **`neutral/300`** (`23035581…`) — ❌ НЕ `text/muted`! |
| `text/disabled` | `#868B87` (1) | **`#868B87`** | `neutral/400` (`b25905b9…`) |
| `text/on-accent` | `#0E1F14` (65) | **`#0E1F14`** | `text/on-accent` (`f95f8bb5…`) — контраст > 13:1 |
| `border/subtle` | `#FFFFFF` 6%/8%/10%/25%, стиль 100% ❌ | **`#FFFFFF` 10%** | *(❌ НЕ привязывать сломанный `border/subtle`)* |
| `border/accent-subtle` | `#A8F5BE` 20% (36), 60% (2) | **`#A8F5BE` 24%** | *(стиля нет — задавать `#A8F5BE` 24% вручную)* |
| `border/accent` | `#A8F5BE` 90–100% (82) | **`#A8F5BE`** | `accent/mint` (`86e10f45…`) |
| `semantic/success` / `-bg` | `#4ADE80` / `14%` | **`#4ADE80`** / **`14%`** | `semantic/success` / `semantic/success-bg` |
| `semantic/warning` / `-bg` | `#F5C451` / `14%` | **`#F5C451`** / **`14%`** | `semantic/warning` / `semantic/warning-bg` |
| `semantic/error` / `-bg` | `#FF6B6B` / `14%` | **`#FF6B6B`** / **`14%`** | `semantic/error` / `semantic/error-bg` |
| `semantic/info` / `-bg` | `#6BB6FF` / `14%` | **`#6BB6FF`** / **`14%`** | `semantic/info` / `semantic/info-bg` |

> **Запрещённые цвета:** `#A9ADAA` (дрифт `text/muted`), `#8A38F5` (случайная фиолетовая обводка), `#FFFFFF` с opacity `6%` / `8%` / `25%` / `100%` для рамок.

---

## 3. Типографика: единая Mobile-First шкала (9 стилей, `Inter`, `line-height` кратен `4px`)

| Найдено (Desktop) | Целевая роль (Mobile) | Weight | Size / Line-Height | Letter-Spacing | Применение |
|---|---|---|---|---|---|
| `Display` 84px / 100% | **`Display`** | Inter Medium | **`36px / 40px`** | `-2%` | Hero-заголовок лендинга |
| `H1` 56px / 105% | **`H1`** | Inter Medium | **`28px / 32px`** | `-2%` | Заголовок экрана |
| `H2` 44px / 105% | **`H2`** | Inter Medium | **`24px / 28px`** | `-2%` | Заголовок секции / bottom sheet / урока |
| `H3` 30px / 110% | **`H3`** | Inter Medium | **`20px / 24px`** | `-1%` | Заголовок карточки / модуля Lab / empty state |
| `Body` 20px + `Small` 16px | **`Body`** | Inter Regular | **`16px / 24px`** | `0%` | Основной текст, значения в `Input` (`≥ 16px`!) |
| `Caption` 14px | **`Body S`** | Inter Regular | **`14px / 20px`** | `0%` | Подзаголовки, описания карточек, хелперы |
| `Caption` 14px (мета) | **`Caption`** | Inter Regular | **`12px / 16px`** | `0%` | Eyebrow, бейджи, мета-данные, `Divider`, `BottomTabBar` |
| `Button/Large` 20 + `Small` 16 | **`Label`** | Inter Medium | **`16px / 20px`** | `-1%` | Кнопки, табы |
| `Button/Small` 16 (compact) | **`Label S`** | Inter Medium | **`14px / 20px`** | `-1%` | Фильтры-чипы, инициалы аватара |

---

## 4. Радиусы скругления (12 значений → ровно 5 токенов)

| Найдено в макете | Токен | Значение | Где применять |
|---|---|---|---|
| `3`, `4`, `5`, `6px` | `radius/xs` | **`4px`** | Прогресс-бары, мелкие метки, чекбоксы |
| `9`, `10`, `12px` | `radius/sm` | **`12px`** | Кнопки, `Input`, `Tabs`, `Dropdown`, `Alert` |
| `14`, `16`, `18px` | `radius/md` | **`16px`** | Карточки, `List item`, контейнеры Lab |
| `20px` | `radius/lg` | **`20px`** | Bottom sheet (`20/20/0/0`), модальные окна |
| `48px` / круглые | `radius/full` | **`9999px`** | Аватары, `IconButton`, `Switch`, `Button/CTA`, pill-чипы |

---

## 5. Отступы и паддинги (строгая сетка `4px`)

### 5.1. Gaps (`itemSpacing`)
- **Убираем вне сетки:** `6`, `10`, `14`, `18`, `28`, `36px`.
- **Разрешённая шкала:**
  - `space/1` = **`4px`** (микро: лейбл → хелпер, заголовок → подзаголовок в плотной строке)
  - `space/2` = **`8px`** (внутри контролов, заголовок → описание, чип-сетка)
  - `space/3` = **`12px`** (поля формы, элементы списка, `Divider`, внутри карточки)
  - `space/4` = **`16px`** (поля экрана `padding-inline`, padding карточек, между карточками)
  - `space/5` = **`20px`** (между крупными блоками в компактном вьюпорте, отступ между секциями урока)
  - `space/6` = **`24px`** (разделение логических секций экрана)
  - `space/8` = **`32px`** (нижний safe area, крупные секции)
  - `space/12` = **`48px`** (вертикальный ритм лендинга)

### 5.2. Канонические паддинги и размеры контейнеров

| Контейнер | Найдено (разнобой) | Чистое правило Mobile-First |
|---|---|---|
| Корневой экран (`390×844` / `375×812` / `320×568`) | `40/60/0/60`, `0/60/0/60` | Root `padding: 0` → `StatusBarSpacer` (`44px`; `20px` на `320×568`) → `TopBar` (`h: 56`, `pad: 0 16`) → `ScrollArea` (`h: FILL`, `clipsContent: true`, `overflowDirection: VERTICAL`, `pad: 16 16 32 16` [`16 16 12 16` на `320×568`]; при full-bleed чипах — `pad: 16 0 24 0` + `0 16` на секциях) |
| Карточка (Course / Lesson / Pricing / Lab) | `28/26/28/28`, `36/36/32/36` | `padding: 16px`, `gap: 12px`, `radius: 16px`, `bg/surface`, `border/subtle` (активная: `border/accent-subtle`) |
| Bottom Sheet / Мобильная модалка | `448px` / `432px`, `pad: 36` | `w: FILL`, `padding: 12 16 32 16` (`12 16 12 16` на `320×568`, grabber `36×4`), `radius: 20/20/0/0`, backdrop `#000000 60%` |
| Sticky Footer / Bottom Tab Bar | — | `w: FILL`, `bg/base`, top border `#FFFFFF 10%`; `StickyFooter`: `pad: 12 16 32 16` (`12 16 12 16` на `320×568`); `BottomTabBar`: `pad: 8 8 32 8` (`8 8 12 8` на `320×568`), 4 таба `FILL × 52px` |
| Кнопки / Чипы / Аватар (вне Gen 2) | `5/5/5/14`, `7/14/7/14`, `10/18/10/18` | Кнопка: `pad: 12 16`, `h: 48px`; Чип: `pad: 12 16`, `h: 44px`, `radius: 9999` (Selected: `accent/mint` + `text/on-accent`; Default: `bg/surface` + `#FFFFFF 10%` + `text/primary`); Аватар: `44×44` тач-бокс + круг `36×36` |

---

## 6. Эффекты (4 канонических токена, без вилок)

| Токен | Тип и точные параметры | Применение |
|---|---|---|
| `glow/ambient` | `LAYER_BLUR`, `radius: 160px` | `Glow arcs` (`ABSOLUTE`, **`clipsContent: false`**, `x: 0, y: -80, w: ширина экрана, h: 240`), внутри `ELLIPSE` (`x: 0, y: 0, w: ширина экрана, h: 240`, `accent/glow` + `opacity: 0.20`) |
| `glow/accent` | `DROP_SHADOW`, `x: 0, y: 0, blur: 24px, spread: 0, #5CF2A2 25%` | Активные узлы симулятора в `Lab 1–4` и `Button/CTA` |
| `elevation/modal` | `DROP_SHADOW`, `x: 0, y: 16px, blur: 48px, spread: 0, #000000 50%` | Центрированные диалоги, выпадающее меню `Dropdown (Open)` |
| `elevation/sheet` | `DROP_SHADOW`, `x: 0, y: -8px, blur: 32px, spread: 0, #000000 50%` | Прижатый к нижнему краю `Bottom Sheet` (тень направлена вверх) |
