[← До змісту](README.md)

# 🌐 Сайт

## Де лежить

| | Посилання |
|---|---|
| Тестова копія (працює зараз) | https://t-pavlo.github.io/WoodSpirit/ |
| Зібраний сайт на GitHub | https://github.com/T-Pavlo/woodspirit |
| Джерело сайту (артефакт) | https://claude.ai/artifact/MH2tTPkHq9TxnEa3zP3gWA |
| Версія 2 (нові правки) | https://claude.ai/artifact/QYXr37PhD4xvTtXVDMWQve |
| Майбутня адреса | woodspirit.pl (домен ще треба купити, див. [Домен](06-domena-i-publikacja.md)) |

> Тестова копія закрита від Google (`noindex`) і без тестових відгуків. Перед публікацією на домені `noindex` прибираємо.

## Сторінки

7 сторінок × 3 мови. Головна мова — польська.

| Сторінка | PL | UA | EN |
|---|---|---|---|
| Головна | `/` | `/uk/` | `/en/` |
| Послуги і ціни | `/uslugi/` | `/uk/posluhy/` | `/en/services/` |
| Реалізації | `/realizacje/` | `/uk/realizatsii/` | `/en/projects/` |
| Про нас | `/o-nas/` | `/uk/pro-nas/` | `/en/about/` |
| FAQ | `/faq/` | `/uk/faq/` | `/en/faq/` |
| Контакти + «Wolne terminy» | `/kontakt/` | `/uk/kontakty/` | `/en/contact/` |
| Політика приватності | `/polityka-prywatnosci/` | `/uk/polityka-pryvatnosti/` | `/en/privacy-policy/` |

Посібники з догляду лежать на сайті в `assets/docs/` (PL, UA, EN).

## Правила сайту

- **Лише темна тема.**
- **Без форм, cookie і аналітики.** Контакт: телефон, WhatsApp, e-mail. Тому на сайті немає банера про cookie.
- Статичний сайт: збирається Node-скриптом (`sharp` для фото, `@fontsource` для шрифтів).
- Фото з брифу (48 штук) і логотип: в [артефакті брифу](https://claude.ai/artifact/F84JCQvG1QHNVgdfkPDxsE).

## Як оновити сайт

1. Відкрити артефакт сайту і прочитати `source/HANDOFF.md`: там повний стан і порядок збирання.
2. Внести правки в `source/`.
3. Зібрати: `npm run build` (тест) або `npm run build:prod` (для домену, без `noindex`).
4. Викласти зібране в репозиторій `woodspirit` (GitHub Pages) або на хостинг.

## Що вже є, а що ні

- ✅ 7 сторінок трьома мовами, ціни, FAQ, реалізації
- ✅ Блок «Współpracujemy z salonami» на головній і «Про нас»
- 🟡 «Wolne terminy» на сторінці контактів: зараз приклад дат, джерело — [календар шефа](05-kalendarz.md)
- 🟡 Відгуки: тестові прибрано, потрібні справжні з Google
- 🟡 Правки з версії 2 ще не перенесені в основний сайт
- 🟡 Блок партнерів з вікном салонів — окрема чернетка ([Партнери](04-partnerzy.md))
