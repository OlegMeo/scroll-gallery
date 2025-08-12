# Scroll‑gallery — шаблон для деплоя без плашки ChatGPT

Эта папка — **чистый статический сайт** (HTML/CSS/JS). Открыв его на своём домене
или через GitHub Pages / Vercel / Netlify, вы больше не увидите плашку
«Вы просматриваете пользовательский контент…», потому что это уже НЕ Canvas/ChatGPT.

## Как использовать
1. Скопируйте ваш HTML/JS/CSS/изображения в эту папку.
   - Замените содержимое `index.html`, `styles.css`, `script.js` своим кодом.
2. Откройте `index.html` локально — уже без плашки.
3. Задеплойте одним из способов ниже.

## Деплой — самый быстрый способ (GitHub Pages)
1. Создайте публичный репозиторий на GitHub, например `scroll-gallery`.
2. Загрузите файлы из этой папки в корень репозитория.
3. В GitHub: Settings → Pages → **Build and deployment** → *Deploy from a branch*.
4. Выберите `branch: main`, `folder: / (root)`, нажмите **Save**.
5. Через 1–2 минуты сайт будет доступен по адресу вида: `https://<ваш_логин>.github.io/scroll-gallery/`.

## Деплой на Vercel
1. Зайдите на [vercel.com](https://vercel.com), импортируйте этот репозиторий.
2. Vercel автоматически поймёт, что это статический сайт, и деплойнет.
3. Получите адрес вида `https://scroll-gallery.vercel.app`.

## Деплой на Netlify
1. Зайдите на [netlify.com](https://www.netlify.com/), **Add new site** → *Import an existing project*.
2. Подключите репозиторий. Build команд не требуется. Publish directory: `/`.
3. Готово.

## Советы
- Если у вас было приложение в Canvas, просто перенесите получившийся HTML/JS сюда.
- Если у вас есть сборка (Vite/Next/React и т.п.), положите **уже собранные** файлы (`dist/`) в корень.
