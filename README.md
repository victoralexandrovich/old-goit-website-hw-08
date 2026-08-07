# GoIT homework 8 - WebStudio landing page

WebStudio landing page markup - HTML/CSS/JS homework assignment for the GoIT course. Includes hero, about, team, portfolio, clients and contact sections.

**What was done:**
- Cloned the previous homework repository and continued work on top of the existing markup
- Implemented responsive markup for all elements of the main page (`index.html`)
- Used a Mobile First approach with the `(min-width: )` media feature when writing styles
- Wrapped styles needed only within a specific range in `(min-width: ) and (max-width: )` or `(max-width: )` media queries, avoiding unnecessary duplication
- Layout built around three breakpoints: 480px, 768px and 1200px
- Added a `viewport` meta tag in the `<head>` of all pages
- All background and content raster images are responsive and support `x1`/`x2` pixel density screens
- Used `min-device-pixel-ratio` and `min-resolution` media features for responsive background images
- Implemented markup and styling for the mobile menu
- Mobile menu script connected as a separate `mobile-menu.js` file
- No horizontal scrollbar appears when viewing the page on any device from 480px width
- Continued using the BEM methodology and SASS preprocessor from the previous homework
- Connected the minified `main.min.css` file from the `css` folder in `index.html` and `portfolio.html`
- Code formatted with Prettier and validated with the W3C HTML validator (no errors)
- Deployed via GitHub Pages, link added to the repository header

============================================================================

# Домашнє завдання 8 GoIT — лендінг WebStudio

Верстка лендінгу студії WebStudio — домашнє завдання курсу HTML/CSS/JS на GoIT. Реалізовано секції: головна, про нас, команда, портфоліо, клієнти та контакти.

**Що зроблено:**
- Склоновано репозиторій попереднього домашнього завдання, робота продовжена поверх існуючої розмітки
- Виконано верстку адаптивної версії всіх елементів головної сторінки (`index.html`)
- При написанні стилів використаний Mobile First підхід і медіа-функція `(min-width: )`
- Стилі, необхідні тільки у певному проміжку, закриті в медіа-запити `(min-width: ) and (max-width: )` або `(max-width: )`, без зайвого дублювання
- Верстка виконана щодо трьох точок перелому: 480px, 768px і 1200px
- У всіх сторінок в блоці `<head>` додано метатег `viewport`
- Всі фонові і контентні растрові зображення респонсивні та підтримують екрани щільністю x1 і x2
- Для респонсивних фонових зображень використані медіа-функції `min-device-pixel-ratio` і `min-resolution`
- Виконана розмітка і оформлення мобільного меню
- Скрипт мобільного меню підключений окремим файлом `mobile-menu.js`
- При перегляді сторінки на будь-якому пристрої шириною від 480px горизонтальна смуга прокручування не з'являється
- Продовжено використання методології BEM та препроцесора SASS з попереднього домашнього завдання
- У файлах `index.html` і `portfolio.html` підключений мініфікований файл стилів `main.min.css` з папки `css`
- Код відформатовано Prettier та перевірено валідатором W3C без помилок
- Налаштовано GitHub Pages, посилання на живу сторінку додано в шапку репозиторія
