# Changelog

## 1.1.0

- Проведён 4-итерационный цикл проверки на изолированных субагентах (Blind Tester + Strict Auditor) по всем 6 сценариям (Auth + ошибка, Каталог курсов + чипы + Bottom Tab Bar, Экран урока + Sticky Footer, Bottom Sheet + замена Checkbox, Empty State + стресс-тест `320px`, Несуществующие виджеты) с 2 чистыми итерациями подряд (**0 Critical, 0 Major**).
- Устранены противоречия между `SKILL.md`, `keys.md`, `tokens.md` и `icons.md`:
  - Выписаны полные ключи всех 36 локальных Paint Styles в `keys.md`; явно выделен обход 2 сломанных стилей (`border/subtle 100%` → `#FFFFFF 10%` вручную; `text/muted #A9ADAA` → `neutral/300 #A9AEAA`).
  - Синхронизирована единая mobile-типографика из 9 ролей (`Inter`) со строгой кратностью `line-height` сетке `4px` (`16 / 20 / 24 / 28 / 32 / 40px`) без вилок «или».
  - Проведена живая инспекция remote-мастеров Gen 2 в Figma: задокументированы реальные лимиты текста на `320px` (`Input Helper ≤ 30`, `List item Title ≤ 24 / Sub ≤ 30`, `Switch ≤ 22`, `Button ≤ 24` / `≤ 20` в карточке, `Alert Title ≤ 26`), поведение `Helper#40:57` (только `State=Error`) и отсутствие `#id` опций в `Dropdown Open`.
  - Устранено противоречие `Content h: HUG` vs вертикальный скролл (`ScrollArea h: FILL, clipsContent: true, overflowDirection: VERTICAL`), добавлены правила Safe Area для `390/375px` (`44/32px`) и `320×568` (`20/12px`), а также full-bleed горизонтальный скролл чипов.
  - Зафиксированы конкретные mobile-паттерны: `TopBar`, `Bottom Tab Bar`, `Sticky Footer` (с `Button Primary`), `Bottom Sheet` (с `elevation/sheet y: -8px` и внутренним скроллом на `320×568`), `Filter Chip`, `Avatar`, `Progress Bar`, `Empty State` (без двойного `pad-inline`), `Divider`, `Glow arcs` (`clipsContent: false`), исключение бренд-логотипов (`Brand/Google`) и политика честности для отсутствующих виджетов.
  - Усилен `description` в `SKILL.md` (RU/EN триггеры, `320/375/390px`, экраны, виджеты и негативная граница для сторонних проектов).

## 1.0.0

- Первая версия mobile-first дизайн-скилла Hero Academy (`hero-academy-mobile-first`).
- Проведён полный аудит Figma-файла `Hero academy` (`BuU4lbp5qJuwzi8q8SA4NX`).
- Собраны справочники `keys.md`, `tokens.md`, `icons.md` и базовый `SKILL.md`.
