# Hero Academy — Каталог компонентов и ключей (`keys.md`)

> Источник: Figma-файл **Hero academy** (`fileKey: BuU4lbp5qJuwzi8q8SA4NX`).
> Аудит проведён по обеим страницам файла (`0:1` и `29:159`), включая внутреннее устройство инстансов Generation 2.

---

## 1. Структура файла (страницы и экраны)

| Страница | Page ID | Кол-во экранов | Компоненты | Статус |
|---|---|---|---|---|
| `Hero academy: machine learning course` | `0:1` | 28 экранов/модалок + палитра + 4 референса | 6 локальных нод + 88 инстансов (в т.ч. Gen 2 remote) | **Рабочая страница** |
| `Previous work without research` | `29:159` | 14 desktop-экранов (`1440×1024`) | 0 | ❌ **Архив — НЕ использовать** |

### Ключевые экраны на странице `0:1`

| Группа | Экраны (Name) | Node ID | Размер (px) |
|---|---|---|---|
| **Landing** | `Landing - Hero Academy` | `23:43` | `1440×1024` |
| **Auth Modals** | `Modal - sign in` (основная / короткая) | `33:137`, `49:1266` | `448×656`, `448×441` |
| | `Modal - sign up`, `Modal - wrong password` | `33:212`, `61:1856` | `448×745`, `432×599` ⚠️ |
| | `Modal - forget password`, `Modal - Enter code` (×2) | `49:1199`, `49:1242`, `57:1638` | `448×385` |
| | `Modal - Password changed`, `Modal - Account created` | `49:1587`, `57:1617` | `448×349`, `448×324` |
| **Onboarding** | `Goal / Default`, `Error`, `Selected`, `Level / Default`, `Done / Success` | `61:1950`, `63:859`, `63:919`, `63:998`, `63:1036` | `1440×900` |
| **App Core** | `Home`, `Profile` | `39:230`, `39:98` | `1440×1024` |
| **Pricing** | `Offer/Month` & `Offer/Year` (`Not signed in` / `Signed in`) | `39:353`, `63:1073`, `45:538`, `63:1186` | `1440×1024` |
| **ML Labs** | `Lab 1 / Neuron` … `Lab 5 / Checkpoint` | `49:756`, `49:884`, `49:1010`, `49:1307`, `49:1461` | `1440×1024` |

---

## 2. Компоненты Generation 2 (ОСНОВНАЯ СИСТЕМА — использовать в первую очередь)

> Все 9 компонентов ниже имеют `remote: true` (вставляются через `importComponentByKeyAsync`).
> **Важно:** их нативные высоты (`53`, `73`, `83`, `98`, `66`, `29`) зафиксированы в remote-мастерах — принимать как есть без детача.

### Сводка внутреннего поведения на `320px` / `375px` / `390px` (проверено в Figma)

| Компонент | Layout & Sizing | Внутренние шрифты | Ограничения на `320px` (контент `288px`) |
|---|---|---|---|
| `Button` | `HORIZONTAL`, `h: 48`, `vSizing: HUG` | `label`: `16px`, `HUG` | Нет слота иконки; на `288px` помещается до ~24 знаков, внутри карточки `256px` на `320px` — **`≤ 20` знаков** |
| `Input` | `VERTICAL`, `hSizing: FILL`, `vSizing: HUG` (`73`/`98`); `field`: `h: 48`, `pad: 12/16` | `label`: `14px` `HUG`; `value`: **`16px` `FILL`** ✅; `helper`: `14px` **`WIDTH_AND_HEIGHT`** ⚠️ | `value` сжимается чисто (`≥16px`, без зума iOS); **`helper` не переносится** → держать ошибку `≤ 30` знаков! В `Password` нет иконки «глаз»; в `Search` нет встроенной кнопки очистки и `Label#40:25` не имеет boolean-скрытия (оставлять короткий лейбл, например `"Поиск"`) |
| `Tabs` | `HORIZONTAL`, `hSizing: FILL`, `h: 53`; `tab 1/2`: `FILL`, `pad: 12/0` | `label 1/2`: `16px`, `HUG` | Каждый сегмент `~140px` на `320px` → помещается до ~12 знаков («Регистрация» влезает) |
| `List item` | `HORIZONTAL`, `hSizing: FILL`, `h: 64` (`Selected: 66` ⚠️); `icon: 36×36`, `trailing: 16×16` | `title`: `16px` **`WIDTH_AND_HEIGHT`** ⚠️; `sub`: `14px` **`WIDTH_AND_HEIGHT`** ⚠️ | **Текст не переносится!** Держать `Title ≤ 24` знаков, `Sub ≤ 30` знаков на `320px`. `Selected` выше на `2px` из-за remote stroke |
| `Alert` | `HORIZONTAL`, `hSizing: FILL`, `vSizing: HUG` (`66–83`); `icon: 20×20` | `title`: `16px` `HUG`; `message`: **`14px` `HEIGHT + FILL`** ✅ | `message` переносится на 2+ строки корректно; `Title` держать `≤ 26` знаков |
| `Dropdown` | `VERTICAL`, `hSizing: FILL`, `h: 73` (`Open: 236`); `field`: `h: 48`, `pad: 12/16` | `label`: `14px` `HUG`; `value`: **`16px` `FILL`** ✅ | Сжимается чисто на `320px` |
| `Switch` | `HORIZONTAL`, `hSizing: FILL`, `h: 24`; `control: 44×24` | `label`: `16px` **`WIDTH_AND_HEIGHT`** ⚠️ | **Не переносится** (`Label ≤ 22` знаков на `320px`). Обязательно оборачивать в строку `h: ≥ 48px` для тач-зоны! |
| `Logo` | `55×29` fixed | — | Использовать везде вместо сырого фрейма `Logo/Hero` |
| `Header` | `1440×80` fixed (desktop only) | — | ❌ **НЕ использовать на mobile** |

---

### 2.1. `Button` (`COMPONENT_SET`)
- **Node ID:** `61:1803` | **Key:** `a56330de5033a7a5cee05f9766272d126c42b9c7`
- **Свойства:** `Label#40:0` (`TEXT`, default `"Button"`), `Type` (`Primary`, `Secondary`, `Text`, `Destructive`), `State` (`Default`, `Hover`, `Pressed`, `Focus`, `Disabled`, `Loading`)

| Variant | Node ID | Key | Size |
|---|---|---|---|
| `Type=Primary, State=Default` | `61:1804` | `786694e3bbe68cf3d82420480c69e3c655c0eeaa` | `98×48` |
| `Type=Primary, State=Hover` | `61:1806` | `28335e81f2faaa10676e93b20cfc8b02d53fff08` | `98×48` |
| `Type=Primary, State=Pressed` | `61:1808` | `f9ff2e45e9b51b20dd3f33b3f7c52bb5bfc7f2fb` | `98×48` |
| `Type=Primary, State=Focus` | `61:1810` | `e476e11543d11a640b388b1b471e0b182a374215` | `98×48` |
| `Type=Primary, State=Disabled` | `61:1812` | `bb3e8acd778d36a94120285b8dd3394bd8795419` | `98×48` |
| `Type=Primary, State=Loading` | `61:1814` | `87b84a7c0d8c48e96c5a6d0317efc08bfd8979e0` | `122×48` |
| `Type=Secondary, State=Default` | `61:1817` | `b680a4f7905a68e7e8250ebd1d73296786de3415` | `100×48` |
| `Type=Secondary, State=Hover` | `61:1819` | `bd9c118553fdd9339b3dc4c92e0344e914604dfe` | `100×48` |
| `Type=Secondary, State=Pressed` | `61:1821` | `e1bab6a0ad75194e731e5c245c8f267fb1a5889f` | `100×48` |
| `Type=Secondary, State=Focus` | `61:1823` | `294bee7b2e54b390818f31aaa49cde833d7eb00b` | `98×48` |
| `Type=Secondary, State=Disabled` | `61:1825` | `d3391176bc5002d25ca97ceab0458ebcda8707c1` | `100×48` |
| `Type=Secondary, State=Loading` | `61:1827` | `8e70b8ccd4459f65e0d0a5c2354c61bd87a8549b` | `124×48` |
| `Type=Text, State=Default` | `61:1830` | `9855761f2b2a96baff077ed7595e1815bfd8ce17` | `98×48` |
| `Type=Text, State=Hover` | `61:1832` | `558289b26d9a7e2a1d4cf85b24b80aba47d22ccd` | `98×48` |
| `Type=Text, State=Pressed` | `61:1834` | `e4fb34b587efbf9d3210fe4e7ee74798c2fec317` | `98×48` |
| `Type=Text, State=Focus` | `61:1836` | `684dc85d2a4f7eb0a4ce651495510563e91c0664` | `98×48` |
| `Type=Text, State=Disabled` | `61:1838` | `1fcea91234b2a590fb8e4dc235692b0ea7766157` | `98×48` |
| `Type=Text, State=Loading` | `61:1840` | `ffc794bafa023fcf31d22b19f6f72083b7877c93` | `122×48` |
| `Type=Destructive, State=Default` | `61:1843` | `193dec709d0be6db9b72666039bc1211cb64e85d` | `98×48` |
| `Type=Destructive, State=Hover` | `61:1845` | `c17a692b0e51848c11186cc6c18f484f0679ca62` | `98×48` |
| `Type=Destructive, State=Pressed` | `61:1847` | `ace99de984ff06397ac26dbeb47a9715287e7a52` | `98×48` |
| `Type=Destructive, State=Focus` | `61:1849` | `ae0235f1810175b51735f7432a7869b1ba027bb2` | `98×48` |
| `Type=Destructive, State=Disabled` | `61:1851` | `6df716d25b52321156f87b356b6250ce3aed7bd4` | `98×48` |
| `Type=Destructive, State=Loading` | `61:1853` | `aa45429efea94ae7be783c8175264e7a1c1bb6a1` | `122×48` |

### 2.2. `Input` (`COMPONENT_SET`)
- **Node ID:** `61:1701` | **Key:** `2e03c1898f6a83a3b2042d8fa9c1a389eb01428a`
- **Свойства:** `Label#40:25` (`TEXT`, `"Email"`), `Value#40:41` (`TEXT`, `"name@example.com"`), `Helper#40:57` (`TEXT`, `"Wrong email or password"` — **виден только в `State=Error` (`98px`); в остальных состояниях (`73px`) скрыт и не требует задания**), `Type` (`Text`, `Password`, `Search`), `State` (`Default`, `Focus`, `Filled`, `Error`, `Disabled`)

| Variant | Node ID | Key | Size |
|---|---|---|---|
| `Type=Text, State=Default` | `61:1702` | `242afeeb95c25ca6c9e17977c90af31553d9a95a` | `376×73` |
| `Type=Text, State=Focus` | `61:1707` | `5897bcd377db24447d70f5f0ca1d62b59b3ee564` | `376×73` |
| `Type=Text, State=Filled` | `61:1712` | `298fa73797a1b07970680956c0c2ec9e4f6e8394` | `376×73` |
| `Type=Text, State=Error` | `61:1717` | `e9bb708fa65703850c8a733e5a619b15005fbe36` | `376×98` |
| `Type=Text, State=Disabled` | `61:1722` | `51f012c26fef772a89e970e35b1d120f735e55a9` | `376×73` |
| `Type=Password, State=Default` | `61:1727` | `42d7d429c033f5e84eff9ea2827f5d155c67432f` | `376×73` |
| `Type=Password, State=Focus` | `61:1734` | `74e91570157f12c5bcb8e35e9ebb6ab3b7e179ab` | `376×73` |
| `Type=Password, State=Filled` | `61:1741` | `6a582b995b836b9883bd79883c20007961193216` | `376×73` |
| `Type=Password, State=Error` | `61:1748` | `cacbda62eef151a5b77d1663c57702258bf0226e` | `376×98` |
| `Type=Password, State=Disabled` | `61:1755` | `66c7f3f9a911ac50f94901b37c63fadd8a12030e` | `376×73` |
| `Type=Search, State=Default` | `61:1762` | `939fb4eb436a53f3d12789fe281152fc96016b81` | `376×73` |
| `Type=Search, State=Focus` | `61:1769` | `c040083bc91c9e4a77f1e7a13aed4230cf5a9149` | `376×73` |
| `Type=Search, State=Filled` | `61:1776` | `f0de51ba36a01483fadbd37cfc107960e4b0475d` | `376×73` |
| `Type=Search, State=Error` | `61:1783` | `e108ec856b9c1438cfc28417d21855e12f32a9bd` | `376×98` |
| `Type=Search, State=Disabled` | `61:1790` | `d6893ab0f19fa0773a94a250df421048831b0692` | `376×73` |

### 2.3. `Tabs` (`COMPONENT_SET`)
- **Node ID:** `61:1685` | **Key:** `9c44963db5a53d07c1e397e0cd4d5d54a0ea326d`
- **Свойства:** `Tab 1#42:23` (`TEXT`, `"Log in"`), `Tab 2#42:26` (`TEXT`, `"Sign up"`), `Selected` (`First`, `Second`)
- `Selected=First`: `61:1686` | `0eee92278927f4ca4014b5d713589b8445f887d5` (`376×53`)
- `Selected=Second`: `61:1691` | `60055d12a710fb15bfe247338f42ef5f1fed2946` (`376×53`)

### 2.4. `List item` (`COMPONENT_SET`)
- **Node ID:** `61:1922` | **Key:** `ae351eddf4a398aad14e9c14757bce1748082fdd`
- **Свойства:** `Title#42:61` (`TEXT`, `"Backpropagation"`), `Sub#42:65` (`TEXT`, `"Lesson 7 · 12 min"`), `State` (`Default`, `Hover`, `Selected`)
- `State=Default`: `61:1923` | `a50e16e0105e6ea6230b8a35146ef4784b145673` (`376×64`)
- `State=Hover`: `61:1932` | `df9006acb5984e7b57a92c1fdbaf55d87c7ee2de` (`376×64`)
- `State=Selected`: `61:1941` | `1b75756ff93c729a4881b8e321e2dee76354c4fa` (`376×66` ⚠️ remote stroke)

### 2.5. `Alert` (`COMPONENT_SET`)
- **Node ID:** `63:459` | **Key:** `41d6d9060e827e1a6d68a8274c7c882d1ccd4e15`
- **Свойства:** `Title#43:7` (`TEXT`), `Message#43:12` (`TEXT`), `Type` (`Success`, `Warning`, `Error`, `Info`)
- `Type=Success`: `63:460` | `766de4a3615c6db5910964267dd06587c84328af` (`376×83`)
- `Type=Warning`: `63:466` | `cd5b4641d868048532cbba2e3a9298238e035758` (`376×83`)
- `Type=Error`: `63:472` | `c6687e83766b5c10f498bb69d3aa41f48174fbeb` (`376×83`)
- `Type=Info`: `63:478` | `6b0afa3645115d92f2bb93e81262f4538ba83069` (`376×83`)

### 2.6. `Dropdown` (`COMPONENT_SET`)
- **Node ID:** `63:544` | **Key:** `d7f716cf1602fb31f2c513181e60f011a9d825a5`
- **Свойства:** `Label#42:15` (`TEXT`, `"Level"`), `Value#42:19` (`TEXT`, `"Select your level"`), `State` (`Default`, `Open`, `Disabled`). *(У пунктов раскрытого списка `State=Open` нет текстовых `#id`-свойств в remote-мастере — локализовать опции без детача нельзя.)*
- `State=Default`: `63:545` | `74cd016c85a92bed759e6be0b4203aacf83f0500` (`376×73`)
- `State=Open`: `63:551` | `73ca64e600ad187a948e46746baa8ebede270ba9` (`376×236`)
- `State=Disabled`: `63:564` | `6801c22df082eaab06d04c79b501db0c55983089` (`376×73`)

### 2.7. `Switch` (`COMPONENT_SET`)
- **Node ID:** `63:571` | **Key:** `ed7ce2ed4b75c9b853d81b224a7f95202ca9b294`
- **Свойства:** `Label#42:10` (`TEXT`, `"Switch"`), `State` (`Off`, `On`, `Focus`, `Disabled`)
- `State=Off`: `63:572` | `1665248042bee18c40f8323428bc9449c4eceec1` (`108×24`)
- `State=On`: `63:576` | `6307ddeefe821074edb71c74af3236f78fc61d40` (`108×24`)
- `State=Focus`: `63:580` | `562ba77e604cba530a732e927c55b084bd84f9bf` (`108×24`)
- `State=Disabled`: `63:584` | `092ea58c9f1389ad55af1f5124f9865f8e8e19f2` (`108×24`)

### 2.8. `Logo` (`COMPONENT`, standalone remote)
- **Node ID:** `61:1896` | **Key:** `a55c79473969e6d4eb83873e95ac460b1c7da533` | **Size:** `55×29` | **Свойства:** нет.

### 2.9. `Header` (`COMPONENT_SET`, ТОЛЬКО DESKTOP)
- **Node ID:** `61:1901` | **Key:** `dba3a6aa5502fda7b29e2c604bb1b3a0f73f4902` | **Свойства:** `Auth` (`Guest`, `User`)
- `Auth=Guest`: `61:1902` | `cead2df1829a55cb866c01e919c97238a3d8d8c4` (`1440×80`) — ❌ не использовать на mobile
- `Auth=User`: `61:1911` | `c7f8e8e025a97d509e2c467447d1c6b609d9a383` (`1440×80`) — ❌ не использовать на mobile

---

## 3. Специальный локальный компонент (допускается только для Hero / Lab CTA)

| Имя | Страница | Node ID | Key | Размер | Назначение |
|---|---|---|---|---|---|
| `Button/CTA` | `0:1` (`26:129`) | `26:142` | `90a74a64561afc65058632e0ba62f51f865139db` | `227×54` | Pill-кнопка со стрелкой только для Hero лендинга / запуска Lab (без текстовых свойств) |

---

## 4. Legacy / ЗАПРЕЩЁННЫЕ компоненты (НЕ использовать в новых макетах)

| Имя | Тип / Источник | Node ID | Key | Почему запрещён |
|---|---|---|---|---|
| `Button/Small/Primary` | Local (`0:1`) / Remote | `26:130` / `39:350` | `bdd68ef10d8beb3755920abe6724bd6174fb38d3` | Высота `33px` (< `44px`), нет свойств → заменён на `Button` |
| `Button/Small/Dark` | Local (`0:1`) / Remote | `26:132` / `39:348` | `9ea10ca643a9465186478be45bf5e870f08d1d5e` | Высота `35px` (< `44px`), нет свойств → заменён на `Button` |
| `Component 1` (`Property 1=Default/Variant2`) | Local Set (`0:1`) | `39:72` (`39:71`, `39:73`) | `46561368c4f794314df08e2097e4dd668257a17b` | Высота `37px` (< `44px`), дубль `Tabs` |
| `Button/Large/Primary` | Remote legacy | `33:133` | `b05b9a7633b3a51b75ccdc25be8f1d65f71118e4` | Дубль `Button (Type=Primary)` без свойств |
| `Button/Large/Dark` | Remote legacy | `33:135` | `35244c72aed998b48edbd55f79f9bca717bc9b65` | Дубль `Button (Type=Secondary)` без свойств |
| `Input/Text` | Remote legacy | `33:128` | `0a322e61b5abd8fce9efe0d2301b3384365efc8d` | Дубль `Input` без состояний и свойств |
| `Button/CTA` *(remote-дубль)* | Remote legacy | `39:93`, `23:38` | `d83d9bdfe6838e3712c2722b216e056cafc34f27` | Дубль локального `26:142` |

---

## 5. Ключи ВСЕХ 36 локальных Paint Styles и 9 Text Styles

### 5.1. Семантические Paint Styles (9 шт.)

| Figma Style Name | Роль в `tokens.md` | Hex / Opacity | Style Key | Статус |
|---|---|---|---|---|
| `bg/base` | `bg/base` | `#0E0E0E` | `5c1da4d75c6c424ed46fbbde4ab84572adb9308a` | ✅ Привязывать |
| `bg/surface` | `bg/surface` | `#1B211D` | `fa885f084dfc836b249de9390d43daed1cc5ea1d` | ✅ Привязывать |
| `accent/mint` | `accent/primary`, `border/accent` | `#A8F5BE` | `86e10f456393fd3ab52872760845b5881f6e9d86` | ✅ Привязывать |
| `accent/mint-deep` | `accent/secondary` | `#6FD28F` | `c7e1d64f1f4e4143b513d4c2a13d1473865ece5f` | ✅ Привязывать |
| `accent/glow` | `accent/glow` *(ставить layer opacity `0.2`)* | `#5CF2A2` (100%) | `a1af84f756cf0f4bdcb33af07115c1fed12c4f8e` | ⚠️ Стиль 100%, уменьшать opacity слоя до `20%` |
| `text/primary` | `text/primary` | `#F5F5F5` | `aa7774b47aeedbbe1670852f40ad942a061292f6` | ✅ Привязывать |
| `text/on-accent` | `text/on-accent` | `#0E1F14` | `f95f8bb5b4e9dd631cc71c707b623733fee71de2` | ✅ Привязывать |
| `text/muted` | ❌ СЛОМАН | `#A9ADAA` | `7dce25a5d3b9d0a00ea3b6a278dd6ca3ce4cbd7c` | ❌ **НЕ привязывать** → брать `neutral/300` (`#A9AEAA`) |
| `border/subtle` | ❌ СЛОМАН | `#FFFFFF` (100%) | `60003601236908bb4e91c4f3e58c24affed9a76f` | ❌ **НЕ привязывать** → задавать `#FFFFFF` `10%` |

### 5.2. Status Paint Styles (8 шт.)

| Figma Style Name | Hex / Opacity | Style Key |
|---|---|---|
| `semantic/success` | `#4ADE80` | `16f17083df8df328c5f08a050722a8ffd29dc0ef` |
| `semantic/success-bg` | `#4ADE80` (14%) | `3f8f2f024c24966c01240035e65548f6f226c314` |
| `semantic/warning` | `#F5C451` | `492c7c45facf8fc9caec7830b941532bbb4b674c` |
| `semantic/warning-bg` | `#F5C451` (14%) | `f8a0324770b1acf3aef2cee5b378c04201b038a8` |
| `semantic/error` | `#FF6B6B` | `e53766c8c9eb5fc887b1152098b0c8e5cdc4ede7` |
| `semantic/error-bg` | `#FF6B6B` (14%) | `379e63e4f8caaa6d6da4df62fb776d95cb420cf3` |
| `semantic/info` | `#6BB6FF` | `e908a21d16059970368734d15ade19e9aa166c16` |
| `semantic/info-bg` | `#6BB6FF` (14%) | `9fa5c1389db945a2c884310543902da907e44f5e` |

### 5.3. Палитра `primary/100–900` и `neutral/50–900` (19 шт.)

| Figma Style Name | Hex | Style Key | Примечание / роль |
|---|---|---|---|
| `primary/100` | `#E6FCEC` | `8301bbe5a7add96cda348d99f3ed216d60a2ef1d` | примитив |
| `primary/200` | `#CFF9DB` | `c07f0c992782846d292d123c6d21458253f3f585` | примитив |
| `primary/300` | `#A8F5BE` | `00b495905eb97a245de0f123e4edc86873d9e2f3` | = `accent/mint` |
| `primary/400` | `#8DEBA9` | `b277d68be58349306195eec09cf29d6f146a018e` | примитив |
| `primary/500` | `#6FD28F` | `aecb90c5b5fbcebb436e646ac774a19f95909afa` | = `accent/mint-deep` |
| `primary/600` | `#4FB172` | `e0ac355b00dd54150acd1abe59c938556facad3c` | ✅ роль **`accent/pressed`** |
| `primary/700` | `#3A8D59` | `7c86ce3d1427979ccf6edac103eccd60787aad77` | статус-знак успеха (подложка) |
| `primary/800` | `#2A6A42` | `369c39a83c94daaeff64029d9ce86ac23f60ff5c` | примитив |
| `primary/900` | `#1B4A2D` | `7fb4d95a8715ac66607da1afdd0dd0503a27589c` | примитив |
| `neutral/50` | `#F5F5F5` | `69feb9e3e6c3743d7e7f7ffe71e4ac437cbae9b9` | = `text/primary` |
| `neutral/100` | `#E4E6E4` | `c059305eb45db3420a9a60eaa74f8eb726994fde` | примитив |
| `neutral/200` | `#C9CCC9` | `bbc78c4dec50d5197c7559a11e7351a7180f0c9d` | примитив |
| `neutral/300` | `#A9AEAA` | `23035581017294b0a63a2eb22916b47722c7fb88` | ✅ роль **`text/muted`** (вместо сломанного стиля) |
| `neutral/400` | `#868B87` | `b25905b9f4ac60a87827dfd9a66e1153f84b7001` | placeholder / disabled текст |
| `neutral/500` | `#636864` | `8b8ce364a94ee963a9db56dd8bbea66b8537866b` | disabled границы/иконки |
| `neutral/600` | `#454A46` | `cccf325d25caf4d6757f4d817f10657e4b0b86bf` | примитив |
| `neutral/700` | `#2E332F` | `d682f00b21b84df0f631ca334377ee0b4c6de705` | ✅ роль **`bg/surface-alt`** |
| `neutral/800` | `#1B211D` | `2904a7f96899f647e08e906cbd60c7305490b837` | = `bg/surface` |
| `neutral/900` | `#0E0E0E` | `49bd9482d5e7dae4ad27c6c62c0bd4262cdd89e7` | = `bg/base` |

> **Цвета без Paint Style в файле (задавать вручную до создания Variables):** `bg/elevated` (`#121714`), `border/subtle` (`#FFFFFF 10%`), `border/accent-subtle` (`#A8F5BE 24%`).

### 5.4. Text Styles (9 шт., ТОЛЬКО DESKTOP — на mobile не применять!)

| Style Name | Font / Size / LH / LS | Style Key | Статус для mobile |
|---|---|---|---|
| `Display` | `Inter Medium` / `84px` / `100%` / `-3%` | `da19fd2406f7cb16d685f58ac50e8923d2ce0e5c` | ❌ Desktop only (`mobile: 36/40`) |
| `H1` | `Inter Medium` / `56px` / `105%` / `-3%` | `5f0d6d6729f7fd926fc9968e262be0ad0bdafd5c` | ❌ Desktop only (`mobile: 28/32`) |
| `H2` | `Inter Medium` / `44px` / `105%` / `-3%` | `7cdbc0e004b17d719d147d3e29bdb5e95eeba1df` | ❌ Desktop only (`mobile: 24/28`) |
| `H3` | `Inter Medium` / `30px` / `110%` / `-2%` | `878bc391b1ec9d351b6c838baa518e2d1c8857a1` | ❌ Desktop only (`mobile: 20/24`) |
| `Body` | `Inter Regular` / `20px` / `28px` / `-1%` | `dfe79479c57af4bcf9cf9234d3bf4b97c5a81bad` | ❌ Desktop only (`mobile: 16/24`) |
| `Small` | `Inter Regular` / `16px` / `AUTO` / `0%` | `28655a1490553f16de4d46365e499da5dd008fe0` | ⚠️ `AUTO` LH → задавать `16/24` |
| `Caption` | `Inter Regular` / `14px` / `AUTO` / `0%` | `85b95727d0c8540a8611df49d4487a64b3014d43` | ⚠️ `AUTO` LH → `Body S 14/20` / `Caption 12/16` |
| `Button/Large` | `Inter Medium` / `20px` / `AUTO` / `-1%` | `14a6a59c69fccfb899abb03c6fed3b67637e1b35` | ❌ Desktop only (`mobile: 16/20`) |
| `Button/Small` | `Inter Medium` / `16px` / `AUTO` / `-2%` | `c0cb77b296703b83c9069c0776d46da535b080c1` | ⚠️ `AUTO` LH → `Label 16/20` |
