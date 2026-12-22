# GREEBZ Design

Єдина дизайн-система бренду. Звідси її беруть усі сайти GREEBZ: і B2C-магазин,
і B2B-сайт. Правимо тут, в одному місці.

## Що всередині

| Файл | Що це |
| --- | --- |
| `BRAND-KEY.md` | нормативний документ: колір, типографіка, форма, плашки, логотип, тон. Якщо код і цей файл розходяться, правий цей файл |
| `tokens.css` | машинні значення: змінні `--gz-*` і утиліти `.gz-h1`–`.gz-h5`, `.gz-accent` (танова фраза в заголовку), `.gz-label`, `.gz-container`, `.gz-chip`, `.gz-pill` |
| `components.css` | компоненти, зняті з Figma: головна кнопка, кнопки, поля з підписом, список, прапорець, вкладки, пагінація, посилання, соцмережі. Підключається окремо |
| `site.css` | шапка й підвал сайту: одні на всі сайти GREEBZ. Підключається після `components.css` |
| `astro/Header.astro`, `astro/Footer.astro`, `astro/SplitButton.astro` | розмітка шапки, підвалу й головної кнопки для сайтів на Astro (див. «Шапка й підвал» і «Компоненти») |
| `fonts.css` | `@font-face` для Onest і Martian Mono |
| `fonts/*.woff2` | самі шрифти, канонічні копії |
| `logo/logo.svg`, `logo/mark.svg` | логотип і знак |
| `icons/brand/` | 14 брендових піктограм зі стор. 38 брендбука, кожна в трьох варіантах (див. «Іконки») |
| `icons/ui/` | 46 інтерфейсних іконок: 42 з кадру `Icon` у Figma і 4 наші в тому ж стилі, 24×24, `currentColor` |
| `shapes.svg` | фірмова форма, 9 готових спрайтом |
| `patterns/` | два фірмові патерни зі стор. 39, вектор у Brown Sugar `#3D3428`: `mycelium.svg` (контури міцелію) і `mosaic.svg` (мозаїка форм). Інших кольорів у патерна не буває, приглушувати лише прозорістю |
| `shape.js` | генератор фірмової форми: будує SVG-шлях з оптичною компенсацією радіусів під реальний розмір блока |
| `brandbook/Brandbook.pdf` | джерело норми, 76 сторінок. У пакет не потрапляє |
| `brandbook/logo-print/` | логотипи для друку й партнерів, powered-by. У пакет не потрапляє |

Джерела: брендбук `Brandbook.pdf` (Make Sense, 2025) і Figma
`LOM4YCIo8Ke2eyd4fB1TaH` (файл GREEBZ у команді Максима), сторінка Design. Брендбук дає інваріанти бренду,
Figma дає веб-шар. Де вони розходяться, рішення записане в `BRAND-KEY.md`.

## Як підключити на сайті

```
npm i github:maxromov/greebz-brand-key#v1.9.3
```

Репозиторій публічний, тому ані токена, ані реєстру не треба: Vercel ставить
пакет сам. Версію закріплюємо тегом, і правка тут не ламає сайт: він перейде
на нову версію тоді, коли ви зміните тег у `package.json`.

У головному css сайту, саме в такому порядку:

```css
@import "@maxromov/greebz-brand-key/tokens.css";
@import "@maxromov/greebz-brand-key/components.css";
@import "@maxromov/greebz-brand-key/site.css";
@import "@maxromov/greebz-brand-key/fonts.css";
```

**Шрифти.** `fonts.css` посилається на `/fonts/*.woff2`, бо сайти
передзавантажують їх через `<link rel="preload">` з абсолютним шляхом.
Тому чотири файли з `fonts/` треба один раз покласти в `public/fonts/` сайту.
Шрифти не змінюються, тож це разова дія.

## Що сюди належить, а що ні

Сюди: усе, що однакове для будь-якого сайту GREEBZ. Палітра, шкала, відступи,
радіуси, кнопки, поля, картки, логотип, форма, шапка й підвал.

Не сюди: ритм секцій конкретного сайту, його блоки, екрани, контент. Магазин
і B2B-сайт розкладаються по-різному, і це нормально.

## Версії

Кожен сайт закріплює свою версію. Правка тут не ламає сайт: сайт підтягує
нову версію тоді, коли ви цього захочете, одним рядком у `package.json`.

Реліз: підняти `version`, закомітити, поставити тег, `npm publish`.

## Компоненти

`components.css` підключається окремо від `tokens.css` і нічого в ньому не
перевизначає.

| Клас | Що це | Модифікатори |
| --- | --- | --- |
| `.gz-split` | головна кнопка («Main Button»): підпис у рамці й квадрат зі стрілкою, 52px, до 767px 48px | `--dark`, `--tan`, `--solid`, `--block` |
| `.gz-button` | другорядна кнопка («Button secondary»), 45px | `--fill`, `--stroke`, `--dark`, `--sm` (40px) |
| `.gz-icon-btn` | квадратна кнопка з іконкою, 56px | `--stroke`, `--md` (40), `--sm` (32) |
| `.gz-control` | контурна керівна кнопка, 51px | `--md` (40) |
| `.gz-qty` | лічильник кількості, 28px | , |
| `.gz-tab` | вкладка 45px | `--sm` (37), `--active` або `aria-selected` |
| `.gz-page` | клітинка пагінації, 51px | `--md` (40), `--more` |
| `.gz-input` | поле, `textarea.gz-input` і `select.gz-input`, 52px | `--on-accent` для світлої плити, `--mono` для чисел |
| `.gz-input-error` | текст помилки під полем; порожній не займає місця | `--on-accent` |
| `.gz-field` | обгортка поля: підпис `.gz-field__label` над полем (позначка `.gz-field__opt`), підказка `.gz-field__hint` | `--on-accent` |
| `.gz-select` | обгортка списку: малює стрілку | `--on-accent` |
| `.gz-check` | прапорець із текстом і помилкою під ним | `--on-accent` |
| `.gz-link`, `.gz-nav-link` | посилання й пункт меню | `--on-accent`, `--current` |
| `.gz-social` | кнопка соцмережі, 45px | `--sm` (32), `--on-accent` |

Стани вимкнення читаються з `disabled` або `aria-disabled="true"`, активний
пункт , з `aria-current` чи `aria-selected`, помилка поля , з `aria-invalid="true"`.
Фокус обведено таном, на тані й світлій плиті , темним.

Головна кнопка , одна на екран: перехід, оформлення, відправка форми. `.gz-button` стоїть
поруч як друга за вагою і всередині блоків.

```astro
---
import SplitButton from '@maxromov/greebz-brand-key/astro/SplitButton.astro';
---
<SplitButton href="/products" label="Обрати екстракт" />
<SplitButton type="submit" variant="solid" block label="Надіслати заявку" />
```

З `href` це посилання, без нього , `<button>`. `variant`: `light` на темному (типово), `dark`
контурна на тановій або світлій плиті, `tan` танова, `solid` суцільна чорна з тановим підписом
для відправки форми на тановій плиті; `block` розтягує кнопку на всю ширину, і на телефоні вона не меншає. Без Astro та сама
розмітка: `<a class="gz-split"><span>Підпис</span><span aria-hidden="true">svg icons/ui/arrow-up.svg</span></a>`.

Поле з підписом, підказкою й помилкою:

```html
<div class="gz-field">
  <label class="gz-field__label" for="name">Ім’я<span class="gz-field__opt">необов’язково</span></label>
  <input class="gz-input" id="name" type="text" placeholder=" " aria-describedby="name-err" />
  <span class="gz-field__hint">Як у паспорті</span>
  <span class="gz-input-error" id="name-err"></span>
</div>

<span class="gz-select"><select class="gz-input"><option value="">Оберіть…</option>…</select></span>

<div class="gz-check"><input type="checkbox" id="ok" /><label for="ok">Погоджуюся з <a href="/privacy">політикою</a></label><span class="gz-input-error"></span></div>
```

На тановій плиті ті самі блоки з модифікаторами `--on-accent`: `gz-field--on-accent`,
`gz-input--on-accent`, `gz-select--on-accent`, `gz-check--on-accent`, `gz-input-error--on-accent`.
У полі має бути атрибут `placeholder` (хоча б пробіл): на ньому тримається стан «заповнене».
Пишемо в ньому лише те, що зробити («Почни вводити назву»). Приклад значення («Іван», «+380 XX…») людина сприймає
як уже заповнене поле, тому формат пояснюємо під полем, у `.gz-field__hint`.
Колір під полем для автозаповнення браузера задає `--gz-input-fill`: типово чорна картка,
на полотні постав `var(--gz-surface-0)`.

Свідомі відмінності від макета записані в шапці файлу: бордери не тонші
за 1px, мобільні розміри зроблено модифікаторами, а не медіазапитами, підпис
поля стоїть над полем.

У `tokens.css` лишаються наближення `.gz-chip` і `.gz-pill`.

## Шапка й підвал

Одна шапка й один підвал на всі сайти. Стилі , у `site.css`, розмітка для Astro ,
у `astro/Header.astro` і `astro/Footer.astro`; сайт передає лише свій вміст.
Сайт не на Astro бере `site.css` і повторює розмітку з цих двох файлів.

```astro
---
import Header from '@maxromov/greebz-brand-key/astro/Header.astro';
import Footer from '@maxromov/greebz-brand-key/astro/Footer.astro';
const path = Astro.url.pathname.replace(/\/$/, '') || '/';
---
<Header
  nav={[{ label: 'Каталог', href: '/products' }, { label: 'Про нас', children: [{ label: 'Хто ми', href: '/about' }] }]}
  path={path}
  home={{ label: 'GREEBZ, на головну' }}
  labels={{ menu: 'Меню', nav: 'Основна навігація' }}
  menuContact={{ href: 'https://t.me/…', label: 'Зв’язатись з нами', icon: 'telegram' }}
>
  <a slot="tools" class="gz-header__action" href="/#brief">Залишити заявку</a>
</Header>

<Footer
  home={{ label: 'GREEBZ, на головну' }}
  groups={[{ title: 'Магазин', links: [{ label: 'Усі екстракти', href: '/products' }] }]}
  contacts={[{ icon: 'home', text: 'адреса' }, { icon: 'email', text: 'пошта', href: 'mailto:…' }]}
  social={[{ label: 'Instagram', href: 'https://…', icon: 'instagram' }]}
  copyright="© 2026 GREEBZ"
  links={[{ label: 'Політика конфіденційності', href: '/privacy' }]}
  legal={{ lead: 'Дієтична добавка. Не є лікарським засобом.' }}
/>
```

**Шапка.** Біла плашка з логотипом і меню; від 1200px меню стоїть рядком, нижче
ховається під бургер. Пункт із `children` стає пунктом із підменю. `aria-current`
ставиться за `path`. Меню на телефоні відкриває `<details>`, тому воно працює й
без JS; скрипт компонента лише закриває його (посилання, Esc, клік повз).
Закрити меню зі свого коду: `header.dispatchEvent(new CustomEvent('gz:header-close'))`.

| Проп | Що це |
| --- | --- |
| `nav` | пункти меню: `{ label, href }` або `{ label, children: [{ label, href }] }` |
| `path` | поточний шлях без кінцевого слеша |
| `home` | `{ href?, label }`: посилання логотипа й підпис для скрінрідера |
| `labels` | `{ menu, nav }`: підписи кнопки меню й навігації |
| `menuContact` | останній рядок мобільного меню: `{ href, label, icon?, ariaLabel? }`, `icon` , назва файла з `icons/ui` |
| `logoAlign` | `start` ставить логотип одразу за бургером: коли праворуч довга кнопка й знак по центру не вміщається |

Слот `tools` , кнопки сайту праворуч. Для них є класи: `.gz-header__icon` (квадратна
кнопка 44px: пошук, закриття), `.gz-header__contact` (кнопка зв’язку, видна лише в
рядку десктопа), `.gz-header__action` (головна дія, чорна).

**Підвал.** Танова плита в колонці контейнера: ширша за 1320px не буває. Обов’язкові лише `home` і `copyright`; решта з’являється,
коли передано: `groups` (групи посилань, колонок на десктопі стільки, скільки груп),
`tagline` (рядок під логотипом), `contacts`, `social`, `seller` (продавець поруч із
копірайтом), `links` (нижній рядок), `legal` (`{ lead?, text? }`, приписка). Слот
`fine` , знаки сайту праворуч від приписки, наприклад логотипи платіжних систем.
Зовнішні посилання (`https://…`) відкриваються в новій вкладці.

`.gz-icon` і `.gz-logo` з `site.css` , обгортки для вбудованих svg: розмір іконки
задає `--gz-icon-size`, висоту логотипа , `--gz-logo-h`.

## Іконки

`icons/brand/` , 14 піктограм зі стор. 38 брендбука, витягнуті з PDF як вектор і
приведені до токенів кольору. Імена: `dumbbell`, `bolt`, `brain`, `meditation`,
`chevrons-forward`, `heart`, `shield`, `molecule`, `g-mark`, `walk`, `chevrons-back`,
`flame`, `sun`, `bacteria`, а також `moon` (тихий вечір, сон) і `waves` (тиша в голові), домальовані 24.09.2026 за геометрією набору,
бо в брендбуку для цих двох значень піктограм нема. Лист для ока: `icons/brand-sheet.png`.

Три варіанти на кожну, як у BRAND-KEY §8:

| Файл | Що це | Де доречно |
| --- | --- | --- |
| `<назва>.svg` | контейнер фірмового кольору, гліф вирізано наскрізь | на чорному: гліф читається чорним, на будь-якому іншому тлі , кольором тла |
| `<назва>-inverse.svg` | чорний контейнер, кольоровий гліф | на полотні `#191919` і на світлих плитах |
| `<назва>-glyph.svg` | лише гліф, `fill="currentColor"` | у тексті, кнопках, списках; колір задає CSS  viewBox ужато до самого гліфа з полем 6 %, тож поруч з інтерфейсними іконками він не дрібніє |

Кольори контейнерів закріплені за піктограмами так, як на стор. 38, і не
змінюються: це частина впізнаваності набору.

### Інтерфейсні

`icons/ui/` , 42 іконки з кадру `Icon` у Figma (24.09.2026) і 4 наші в тому ж стилі, домальовані 24.09,
бо в наборі їх нема: `bottle` (флакон), `box` (поштомат), `pin` (відділення), `home` (адреса). Кожна `fill="currentColor"`,
колір задає CSS. Усі 24×24, крім `check-mark` і `cross` (12×12, як у макеті).
Лист для ока: `icons/ui-sheet.png`.

`loupe`, `down-arrow`, `search`, `cart`, `arrow-up`, `arron`, `instagram`, `facebook`, `tiktok`, `phone`, `email`, `filter`, `check-mark`, `cross`, `star`, `star-stroke`, `minus`, `plus`, `gift`, `discount`, `warning`, `telegram`, `viber`, `human`, `brainstorm`, `molecule`, `rocket`, `linkedin`, `bracket`, `calendar`, `eye`, `play`, `link`, `twitter`, `check-marks`, `time`, `money`, `delivery`, `delete`, `lock`, `menu`, `down-arrow-big`.

Джерело , `figma/Icon-frame-2026-09-24.svg`, весь кадр одним файлом.
