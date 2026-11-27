---
name: hero-academy-mobile-first
description: "v1.1.0 — Mobile-first сборка и спецификация макетов в Figma на дизайн-системе Hero Academy (dark + mint-glow, 320/375/390px, сетка 4px, тач-зоны ≥44x44): каталог компонентов с ключами, нормализованные токены, правила консистентности. Use when designing, specifying, building, or auditing any Hero Academy mobile or responsive screen — auth (вход, регистрация, сброс пароля), landing, onboarding, home/catalog (каталог курсов), lesson (урок), profile, pricing offer, modal/bottom sheet, or empty state — in Figma (fileKey BuU4lbp5qJuwzi8q8SA4NX) or as a build spec; or when choosing Hero Academy components, variants, tokens, or checking missing widgets. Do NOT use for unrelated brands or non-Hero Academy projects."
---

# Дизайн-система Hero Academy (Mobile-First) — правила сборки

- **Файл-источник:** `Hero academy`, `fileKey: BuU4lbp5qJuwzi8q8SA4NX`
- **Рабочая страница:** `Hero academy: machine learning course` (`0:1`)
- **Архив (НЕ образец):** `Previous work without research` (`29:159`)
- **Стиль:** Dark UI (`#0E0E0E` / `#1B211D`), мятный акцент (`#A8F5BE`), атмосферное свечение (`#5CF2A2` 20% glow), шрифт `Inter`.

---

## Справочники (`references/`)

| Файл | Что внутри | Когда открывать |
|---|---|---|
| [references/keys.md](references/keys.md) | Ключи (`key`), `nodeId`, варианты, `#id` текстовых свойств, лимиты Gen 2 на `320px`, ключи всех 36 Paint Styles и 9 Text Styles | Пишешь спецификацию или скрипт сборки (`importComponentByKeyAsync`) |
| [references/tokens.md](references/tokens.md) | Единая таблица ролей цветов, mobile-типографика (сетка 4px), отступы, 5 радиусов, эффекты, `Glow arcs` | Назначаешь цвета, шрифты, отступы, радиусы, эффекты |
| [references/icons.md](references/icons.md) | Аудит иконок, `Logo`, стандарт Lucide outline, исключение для бренд-логотипов | Добавляешь иконки, `Close`/`Back`/`Menu`, логотипы |
| [references/changelog.md](references/changelog.md) | История версий | Обновляешь скилл и поднимаешь версию |

---

## Железные правила

1. **Только компоненты Generation 2.** `Button`, `Input`, `Tabs`, `List item`, `Alert`, `Dropdown`, `Switch`, `Logo` вставляй инстансами через `importComponentByKeyAsync` по ключам из `references/keys.md`. Не рисуй кнопки, поля, табы и строки списка сырыми фреймами.
2. **Не детачить инстансы.** Нет нужного состояния, слота иконки или варианта — явно сообщи пользователю, не ломай связь с мастером.
3. **Задавай все текстовые свойства по `#id`.** При вставке инстанса указывай точные `#id` (`Label#40:0`, `Label#40:25`, `Value#40:41`, `Helper#40:57`, `Tab 1#42:23`, `Title#42:61`, `Title#43:7` и т.д.) и локализованный текст под язык запроса — не оставляй английские заглушки мастера в русском экране.
4. **Не брать legacy и архив.** Запрещены страница `29:159`, `Component 1`, `Button/Small/*`, `Button/Large/*`, `Input/Text`, сырой фрейм `Logo/Hero` и desktop `Header (1440×80)` на мобильных экранах.
5. **Брейкпоинты, Safe Area и скролл (`390` / `375` / `320`).**
   - Базовый экран — **`390×844`**, компактный стандарт — **`375×812`**, обязательная проверка на узком — **`320×568`**.
   - **Корневой фрейм:** `padding: 0`, `VERTICAL`, `clipsContent: true`, `fill: bg/base`.
   - **Safe Area (строго кратно `4px`):**
     - `390×844` / `375×812` (notch): `StatusBarSpacer = 44px`, нижний safe area (`paddingBottom` у скролла / `BottomTabBar` / `StickyFooter` / `BottomSheet`) = **`32px`** (никогда `34px`);
     - `320×568` (компакт без notch): `StatusBarSpacer = 20px`, нижний safe area = **`12px`** (чтобы не съедать полезную высоту короткого экрана).
   - **Шапка `TopBar`:** `w: FILL`, `h: 56px`, `padding: 0 16px` (full-bleed ready, без двойного паддинга от корня).
   - **Контент и вертикальный скролл (без противоречия `HUG`/`FILL`):**
     - На фиксированном вьюпорте (с `TopBar` / `BottomTabBar` / `StickyFooter` и на `320×568`) используй `ScrollArea`: `w: FILL`, **`h: FILL`**, `clipsContent: true`, `overflowDirection: VERTICAL`. Нижний паддинг `ScrollArea`: **`32px`** (`12px` на `320×568`) на экранах **без** нижнего бара; **`24px`** (`16px` на `320×568`) на экранах **с** вынесенным `StickyFooter` или `BottomTabBar` (чтобы не дублировать safe area).
     - Если внутри `ScrollArea` есть **full-bleed горизонтальный скролл** (например, лента `FilterChipsRow`), задай `ScrollArea padding: 16 0 24 0` (`16 0 16 0` на `320×568`), а боковые `padding: 0 16` перенеси на дочерние секции и саму ленту чипов (`clipsContent: true`, `overflowDirection: HORIZONTAL`).
     - Статичный `h: HUG` допустим только на корне/секции длинной лендинг-страницы без фиксированных баров.
   - **Закреплённые нижние зоны** (`StickyFooter`, `BottomTabBar`) выноси **вне** `ScrollArea`.
6. **Тач-зона минимум `44×44px`.** Все кликабельные элементы (`Button`, `Tab`, `IconButton`, `AvatarButton`, `FilterChip`, stepper `±`, строка со `Switch`) обязаны иметь тач-зону `≥ 44×44px`. Высота кнопок, полей и контролов в одной строке — **`48px`**. Для пары кнопок (`Secondary` слева + `Primary` справа): на `320px` при сумме текстов `> ~16` знаков перестраивай пару в вертикальный стек `VERTICAL`, `gap: 12`, `w: FILL` (**`Primary` сверху, `Secondary` снизу**).
7. **Цвета только по ролям из `references/tokens.md` (с учётом 2 сломанных стилей).** Привязывай локальные Paint Styles по полным ключам из `references/keys.md`, **КРОМЕ двух сломанных стилей в файле**:
   - ❌ `border/subtle` (`#FFFFFF 100%`) → задавай `#FFFFFF` **10%** вручную (запрещены `6%`, `8%`, `25%`, `100%`);
   - ❌ `text/muted` (`#A9ADAA`) → привязывай стиль **`neutral/300`** (`#A9AEAA`, key `23035581017294b0a63a2eb22916b47722c7fb88`).
   - Для `accent/glow` (`a1af84f7…`) обязательно снижай `opacity` слоя до **`0.20`**. Для `bg/elevated` используй `#121714` (стиля нет). Запрещены `#8A38F5` и `#A9ADAA`.
8. **Строгая сетка `4px` и 5 радиусов.** Все собственные `gap`, `padding` и `line-height` — только `4 / 8 / 12 / 16 / 20 / 24 / 32 / 48px`. Радиусы — только **`4 / 12 / 16 / 20 / 9999px`**.
   - *Исключение для remote-мастеров Gen 2:* нативные высоты (`Tabs 53`, `Input 73/98`, `Alert 66–83`, `List item Selected 66`, `Logo 55×29`, `Button/CTA 54`) принимаются как есть без детача.
9. **Auto-Layout на всех уровнях.** Каждый фрейм, включая `IconButton (44×44)`, `AvatarButton`, `FilterChip` и `Divider`, собирай на Auto-Layout. `ABSOLUTE` допустим только для фонового `Glow arcs` и оверлея `BackdropOverlay` (когда `BottomSheet` показывается поверх живого экрана).
10. **Типографика: `Inter` (`Regular` / `Medium`), `line-height` кратен `4px`.** Не применяй локальные desktop Text Styles на mobile — задавай mobile-шкалу ниже. Все многострочные заголовки и описания ставь в **`w: FILL, h: HUG, textAutoResize: HEIGHT`**, чтобы текст переносился на `320px` без обрезки. В `Input` размер шрифта строго `≥ 16px` (против автозума iOS Safari).
11. **Иконки в одном стиле + бренд-исключение.** UI-иконки — только **Lucide outline**, квадрат `16 / 20 / 24px`, `strokeWeight: 1.5px` (`16/20px`) и `2px` (`24px`), `ROUND` caps/joins; статус-круг — `48×48px`. **Исключение:** официальные бренд-логотипы (`Brand/Google`, `Brand/Apple`) в квадрате `20×20px`.
12. **Ограничения длины текста в remote-мастерах на `320px`.** В мастерах `Input (Error)` (`helper`), `List item` (`title`, `sub`), `Switch` (`label`) и `Button` (`label`) текст стоит в `WIDTH_AND_HEIGHT` (не переносится). На `320px` держи: `Input Helper ≤ 30` зн., `List item Title ≤ 24` / `Sub ≤ 30` зн., `Switch Label ≤ 22` зн., `Button` на всю ширину `288px` `≤ 24` зн. (внутри карточки `256px` — **`≤ 20` зн.**). В `Alert` поле `message` переносится (`HEIGHT + FILL`), `Title ≤ 26` зн. Если ошибка `Input` длиннее `30` зн. — сокращай `Helper#40:57` и выноси детали в `Alert` (или используй `Input Filled` + внешний `Body S` `semantic/error` с `gap: 4`, честно предупредив о потере красной рамки без детача). Для остальных длинных текстов (2–3 строки) используй кастомный Auto-Layout текст с `FILL/HEIGHT`.

---

## Каталог: что когда брать

> Точные `key`, `nodeId` и `#id` свойств — в [references/keys.md](references/keys.md).

| Задача | Компонент (Gen 2) | Вариант по умолчанию | Правило использования |
|---|---|---|---|
| Главное действие (1 на экран) | `Button` (`61:1803`) | `Type=Primary, State=Default` | `h: 48`, `w: FILL` |
| Второстепенное действие | `Button` (`61:1803`) | `Type=Secondary, State=Default` | `h: 48`, `w: FILL` (или 50/50 в паре) |
| OAuth (Google / Apple) | `Button` (`61:1803`) | `Type=Secondary, State=Default` | У `Button` нет icon-слота: ставь чистый `Button Secondary` с текстом («Войти через Google») и сообщи о нехватке `Button/WithIcon`. Если иконка бренда обязательна — пометь `[TEMP]` контейнер (`h: 48`, `radius: 12`, `bg/surface`, `border/subtle (#FFFFFF 10%)`, `gap: 8`, `Brand/Google 20×20` + `Label`) на замену |
| Ссылка («Забыли пароль?») | `Button` (`61:1803`) | `Type=Text, State=Default` | `h: 48`, `w: HUG`, справа сразу под `Input / Password` (до `Primary`, защита от мистапов) |
| Опасное действие | `Button` (`61:1803`) | `Type=Destructive, State=Default` | `h: 48`, `w: FILL` |
| Hero / Lab CTA со стрелкой | `Button/CTA` (`26:142`) | Локальный pill (`54px`) | Только на Landing или запуске Lab; `w: FILL` |
| Поле ввода / Поиск | `Input` (`61:1701`) | `Type=Text\|Password\|Search, State=Default` | `w: FILL`, поле `48px` (`73px` / `98px` в `Error`). В `Password` нет «глаза», в `Search` — нет встроенной кнопки очистки; `Helper#40:57` виден только в `Error` |
| Переключатель 2 режимов | `Tabs` (`61:1685`) | `Selected=First\|Second` | `w: FILL`, `h: 53`; на `320px` до ~12 знаков на таб |
| Строка выбора / пункт урока | `List item` (`61:1922`) | `State=Default\|Selected` | `w: FILL`, `h: 64` (`Selected: 66` в remote-мастере — не детачить) |
| Выбор из списка | `Dropdown` (`63:544`) | `State=Default\|Open\|Disabled` | `w: FILL`, `h: 73` (`236` в `Open`) |
| Переключатель настроек (или замена Checkbox) | `Switch` (`63:571`) | `State=Off\|On` | Оборачивай в Auto-Layout строку `w: FILL, h: 48` (`56` в настройках) для тач-зоны |
| Уведомление / баннер | `Alert` (`63:459`) | `Type=Success\|Warning\|Error\|Info` | Ошибка одного поля → `Input (Error)`; общая ошибка формы/сервера → `Alert (Error)` над формой |
| Логотип Hero Academy | `Logo` (`61:1896`) | Инстанс `Logo` (`55×29`) | Только инстанс, никогда `Logo/Hero` |

---

## Типографика (Mobile, `Inter`, `line-height` кратен `4px`)

| Роль | Weight | Size / Line-Height | Letter-Spacing | Применение |
|---|---|---|---|---|
| `Display` | Medium | **`36 / 40`** | `-2%` | Hero-заголовок лендинга |
| `H1` | Medium | **`28 / 32`** | `-2%` | Заголовок экрана |
| `H2` | Medium | **`24 / 28`** | `-2%` | Заголовок секции / bottom sheet / урока |
| `H3` | Medium | **`20 / 24`** | `-1%` | Заголовок карточки / модуля Lab / empty state |
| `Body` | Regular | **`16 / 24`** | `0%` | Основной текст, значения `Input` (`≥ 16px`) |
| `Body S` | Regular | **`14 / 20`** | `0%` | Подзаголовки, описания карточек, хелперы |
| `Caption` | Regular | **`12 / 16`** | `0%` | Eyebrow, бейджи, мета-данные, `Divider`, `BottomTabBar` |
| `Label` | Medium | **`16 / 20`** | `-1%` | Кнопки, табы |
| `Label S` | Medium | **`14 / 20`** | `-1%` | Компактные чипы, инициалы аватара |

---

## Мобильные паттерны (без додумываний)

- **TopBar (mobile):** `HORIZONTAL`, `w: FILL`, `h: 56`, `pad: 0 16`, `gap: 8`, `SPACE_BETWEEN/CENTER`, опциональная нижняя граница `1px #FFFFFF 10% INSIDE`. Корневые экраны: `IconButton/Menu (44×44)` + `Logo (61:1896)` + `AvatarButton (44×44)`. Вложенные экраны: `IconButton/Back (44×44)` + заголовок `H3 (20/24, CENTER, FILL/HEIGHT)` + правый `IconButton` или `Spacer (44×44)` для симметрии.
- **Auth на mobile:** полноэкранно на `bg/base` (без внешней карточки `bg/surface`).
- **Bottom Sheet (формы, фильтры, подтверждения):** затемнение экрана `#000000 60%` (`BackdropOverlay`), лист `w: FILL`, `bg/surface (#1B211D)`, верхние радиусы `20/20/0/0`, верхняя обводка `#FFFFFF 10%` (`1px INSIDE`), эффект `elevation/sheet` (`y: -8px`), grabber `36×4` (`#FFFFFF 20%`, `radius: 9999`), `padding: 12 16 32 16` (`12 16 12 16` на `320×568`), шапка `H2` + `IconButton Close (44×44)`. При переполнении на `320×568` ограничь `maxHeight` листа (`viewport - topSafeArea - 24`) и сделай внутреннюю форму скроллируемой (`FormScrollArea: h: FILL, clipsContent: true, overflowDirection: VERTICAL`) между фиксированной шапкой и кнопками.
- **Bottom Tab Bar:** вне `ScrollArea`, `HORIZONTAL`, `w: FILL`, `bg/base`, верхняя граница `1px #FFFFFF 10%`, `padding: 8 8 32 8` (`8 8 12 8` на `320×568`), `gap: 4`. Пункты `w: FILL`, `h: 52` (`pad: 4`, `gap: 4`), иконка `24×24 (2px)` + `Caption 12/16`; активный — `accent/mint`, неактивные — `neutral/300`.
- **Sticky Footer (урок / онбординг):** вне `ScrollArea`, `w: FILL`, `bg/base`, верхняя граница `1px #FFFFFF 10%`, `padding: 12 16 32 16` (`12 16 12 16` на `320×568`). Внутри `StickyFooter` всегда используй Gen 2 **`Button (Type=Primary)`** (не `Button/CTA`).
- **IconButton / AvatarButton:** `44×44`, Auto-Layout `CENTER/CENTER`, `radius: 9999`. Для аватара внутри круг `36×36` (`bg/surface`, `border/subtle 1px`, `radius: 9999`, инициалы `Label S` в `accent/mint`).
- **Filter Chip:** `h: 44`, `minW: 44`, `pad: 12 16`, `radius: 9999`, `Label S 14/20`. Активный: `fill: accent/mint`, текст `text/on-accent`; неактивный: `fill: bg/surface`, `stroke: #FFFFFF 10% 1px INSIDE`, текст `text/primary`.
- **Карточка / Обложка / Progress Bar / Badge:** карточка `bg/surface`, `border/subtle` (активная/текущая — `border/accent-subtle #A8F5BE 24%`), `radius: 16`, `pad: 16`, `gap: 12`. Обложка урока: `16:9` (`358×200` / `343×192` / `288×160`), `radius: 16`, `clipsContent: true`. Прогресс-бар: трек `w: FILL, h: 8, radius: 4, neutral/700, clipsContent: true`; заливка `h: FILL, radius: 4, accent/mint` (`semantic/success` при `100%`, точный расчёт `Math.round(trackW × %)` для `390/375/320`). Бейдж: `pad: 4 8, radius: 4, Caption 12/16` (`neutral/700` + `accent/mint` для темы; `semantic/success-bg` + `semantic/success` для «Пройден»).
- **Empty State:** вертикальный стек по центру (`pad: 32 0` внутри `ScrollArea` с `pad-inline: 16`, `24 0` на `320×568` — без двойного горизонтального паддинга!; `pad: 32 16` только как standalone-блок), `gap: 12`: круг `48×48` (`bg/surface`, `border/subtle`, иконка `24×24 2px` в `accent/mint` или `neutral/300`) + `H3` + `Body S` (`neutral/300`, оба `FILL/HEIGHT`, `align: CENTER`) + `Button Primary`.
- **Divider:** простой разделитель в карточке — `FILL × 1px` (`#FFFFFF 10%`); текстовый (`«или»`) — `HORIZONTAL`, `w: FILL`, `h: 16`, `gap: 12`, `CENTER`: `Line (FILL×1)` + `Caption (12/16, neutral/300)` + `Line (FILL×1)`.
- **Glow arcs (mobile):** `FRAME`, `layoutPositioning = ABSOLUTE`, **`clipsContent: false`**, `x: 0`, `y: -80`, `w: ширина экрана`, `h: 240`; внутри `ELLIPSE` (`x: 0, y: 0, w: ширина экрана, h: 240`), `fill: accent/glow` + `opacity: 0.20`, `LAYER_BLUR 160px`.

---

## Чего в системе нет — политика честности

Отсутствуют в библиотеке: **Mobile Top Bar**, **Bottom Tab Bar**, **Sticky Footer**, **Bottom Sheet**, **IconButton (`44×44`)**, **Avatar**, **Filter Chip**, **Checkbox / Radio**, **Course / Lesson / Progress Card**, **Pricing Card**, **Empty State**, **Icon Set (`Icon/*`)**, **Button с иконкой (`Button/WithIcon`)**, **Password Eye Toggle**, **Divider**, **Lab Interactive Controls**, **Calendar / DatePicker / Data Table / Rating**, **Mobile Text Styles & Effect Styles**.

**Правило:**
1. Если просят **отдельный несуществующий интерактивный виджет** (календарь, датапикер, таблицу данных, рейтинг звёздами, мультиселект, чекбокс как самостоятельный компонент) — **НЕ рисуй его из прямоугольников**: прямо сообщи о пробеле и предложи ближайший компонент Gen 2 (`Dropdown`, `List item`, `Tabs`, `Switch`).
2. Если просят **целый экран продукта**, где нужен структурный каркас (Top Bar, Bottom Tab Bar, Bottom Sheet, Course/Lesson Card, Filter Chips, Empty State, Divider) — обязательно перечисли отсутствующие компоненты в ответе, а каркас собери на Auto-Layout строго по токенам `references/tokens.md` и `references/icons.md`, используя реальные инстансы Gen 2 для всех системных контролов.

---

## Порядок работы и чек-лист перед сдачей

1. Выбери паттерн и компоненты по `SKILL.md`.
2. Возьми точные `key`, `nodeId`, `#id` свойств и полные Paint Style Keys из `references/keys.md`, токены из `references/tokens.md`, иконки из `references/icons.md`.
3. При сборке в Figma загрузи `figma-use` (+ `figma-generate-design`), проверь скриншотом через `get_screenshot` (или `node.exportAsync({ format: 'PNG' })`).
4. Сверь перед ответом:
   - все компоненты Gen 2 вставлены с реальными `key` и локализованными `#id`-свойствами, без детача;
   - указаны полные Paint Style Keys, обойдены сломанные `border/subtle 100%` и `text/muted #A9ADAA`, нет desktop Text Styles;
   - все собственные отступы, радиусы и `line-height` кратны `4px`, все тач-зоны `≥ 44×44px`;
   - проверено поведение на `320px` (нет страничного горизонтального скролла, длинные тексты переносятся в `FILL/HEIGHT`, соблюдены лимиты remote-мастеров, пересчитана ширина прогресс-бара, настроен `ScrollArea h: FILL`);
   - явно перечислено, чего не хватает в библиотеке.
