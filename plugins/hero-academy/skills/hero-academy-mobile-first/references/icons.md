# Hero Academy — Иконки и брендовая графика (`icons.md`)

> Источник: аудит страницы `Hero academy: machine learning course` (`0:1`, файл `BuU4lbp5qJuwzi8q8SA4NX`).

---

## 1. Текущее состояние в файле

- **Библиотеки иконок (`Icon/*`) в файле НЕТ.** Все UI-иконки собраны сырыми `FRAME` + `VECTOR`.
- **Выявленный разнобой:** 7 несовместимых толщин обводки (`1.2`, `1.3`, `1.33`, `1.4`, `1.5`, `1.67`, `1.88px`), неквадратные боксы (`18×14`), мелкие тач-зоны (`Close 32×32`), нечётный статус-знак `Successfull mark (53×53)` и дублирование логотипа сырым фреймом `Logo/Hero` вместо компонента `Logo (61:1896)`.

---

## 2. Инвентаризация найденных иконок и графики

| Имя слоя в файле | Где встречается | Текущий размер / stroke | Целевая норма (Mobile-First) |
|---|---|---|---|
| `check` | `Offer/*` (40), `Lab 5` (1) | `16×16 / 1.5px`, `20×20 / 1.88px` | `Icon/Check` `16×16` (`1.5px`) / `20×20` (`1.5px`), `#A8F5BE` |
| `menu-icon` | `Home`, `Profile`, `Offer/*` (12) | `18×14 / 1.2px` | `Icon/Menu` `24×24` (`2px`) внутри `IconButton 44×44` |
| `Close` (`x`) | Все `Modal - *` (8) | `32×32 / 1.3px` ⚠️ < 44px | `Icon/Close` `20×20` (`1.5px`) внутри `IconButton 44×44`, `#F5F5F5` |
| `Arrow` | `Button/CTA` (9) | `44×44 / 1.4px` | `Icon/ArrowRight` `20×20` (`1.5px`), `#0E1F14` |
| `icon` *(trailing)* | `List item`, `Dropdown` (10) | `16×16 / 1.33px` | `Icon/ChevronRight` / `ChevronDown` `16×16` (`1.5px`), `neutral/300` |
| `icon` *(leading)* | `List item` в `Onboarding` (9) | `36×36 / 1.33px` | Контейнер `36×36` (в remote `List item`) с иконкой `20×20` (`1.5px`), `#A8F5BE` |
| `icon` *(Alert)* | `Alert` (2) | `20×20 / 1.67px` | `20×20` (`1.5px`), `semantic/error` или `semantic/success` |
| `Successfull mark` | `Modal - Password changed` / `Account created` (2) | `53×53` fill `#3A8D59` | **`48×48`** круг `primary/700` (`#3A8D59`) + `Icon/Check` `24×24` (`2px`, `#F5F5F5`) |
| `Logo` *(компонент)* | `Onboarding/*` (5) | `55×29`, key `a55c79473969e6d4eb83873e95ac460b1c7da533` | ✅ Использовать везде вместо сырого `Logo/Hero` |
| `Vector` *(Lab nodes)* | `Lab 1–4` (19) | `14–56px`, `#6FD28F` / `#5CF2A2` | Отдельная категория `Lab/Node` (data-viz, не UI-иконки) |

---

## 3. Единый стандарт иконок (без вилок)

1. **Базовый стиль UI-иконок:** **Lucide Icons (outline)**, `strokeCap: ROUND`, `strokeJoin: ROUND`.
2. **Строгие размеры и толщина обводки:**
   - **`16×16px`** → `strokeWeight: 1.5px` (списки фич `check`, шевроны, мета-иконки рядом с `Caption`/`Body S`).
   - **`20×20px`** → `strokeWeight: 1.5px` (внутри `Button`, `Input`, `Alert`, `IconButton Close/Back`, `Chip`).
   - **`24×24px`** → `strokeWeight: 2px` (навигация `Menu`, `Bottom Tab Bar`, иконки в заголовках).
   - **`48×48px`** → статусные иллюстрации успеха/ошибки/пустого состояния (`radius: 9999` круг `bg/surface` или `semantic/*-bg` + иконка `24×24`, `2px`).
3. **Тач-обёртка `IconButton`:** любая кликабельная иконка (`Close`, `Back`, `Menu`, `Eye`, `Plus`/`Minus`) оборачивается в Auto-Layout `44×44px` (`HORIZONTAL`, `CENTER/CENTER`, `radius: 9999`).
4. **Исключение для официальных бренд-логотипов (Google, Apple, GitHub):**
   - Бренд-логотипы **не** перерисовываются в Lucide outline — используются официальные векторные знаки в квадратном боксе **`20×20px`** (оригинальные цвета или монохром `#F5F5F5` согласно бренд-гайду).
5. **Минимальный список `Icon/*` для создания в библиотеке:**
   - Навигация: `Icon/Menu`, `Icon/Close`, `Icon/ArrowLeft`, `Icon/ArrowRight`, `Icon/ChevronDown`, `Icon/ChevronRight`
   - Статусы: `Icon/Check`, `Icon/CheckCircle`, `Icon/AlertCircle`, `Icon/AlertTriangle`, `Icon/Info`
   - Формы и контент: `Icon/Eye`, `Icon/EyeOff`, `Icon/Search`, `Icon/Play`, `Icon/Plus`, `Icon/Minus`, `Icon/Home`, `Icon/BookOpen`, `Icon/FlaskConical`, `Icon/User`, `Icon/Sparkles`
   - Бренды (исключение): `Brand/Google`, `Brand/Apple`
