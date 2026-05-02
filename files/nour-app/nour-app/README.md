# nour — аггрегатор полезной еды

Готовый к деплою React-проект на Vite + Tailwind CSS.

## Локальный запуск

```bash
npm install
npm run dev
```

Откроется на `http://localhost:5173`.

Для production-сборки:

```bash
npm run build      # соберёт в папку dist/
npm run preview    # запустит локальный превью собранной версии
```

## Деплой на Netlify

### Способ 1 — через GitHub (рекомендуется)

1. Создайте репозиторий на GitHub и залейте в него этот проект:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/nour-app.git
   git push -u origin main
   ```

2. Зайдите на [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project** → **GitHub** → выберите репозиторий.

3. Netlify сам подхватит настройки из `netlify.toml`:
   - Build command: `npm run build`
   - Publish directory: `dist`

4. Жмите **Deploy** — через 1–2 минуты сайт будет доступен по адресу вида `https://random-name-123.netlify.app`.

5. (Опционально) В **Site settings → Domain management** можно сменить имя поддомена или подключить свой домен.

### Способ 2 — drag-and-drop (без GitHub)

1. Соберите локально:
   ```bash
   npm install
   npm run build
   ```
2. На [app.netlify.com](https://app.netlify.com/drop) перетащите папку `dist/` в окно браузера — сайт зальётся за секунды.

   Минус способа: при каждом обновлении нужно пересобирать и заливать заново вручную.

### Способ 3 — через Netlify CLI

```bash
npm install -g netlify-cli
netlify login
netlify init
netlify deploy --prod
```

## Структура

```
nour-app/
├── index.html              # точка входа
├── netlify.toml            # build-настройки для Netlify
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── public/
│   └── favicon.svg         # лого nour
└── src/
    ├── main.jsx            # монтирование React
    ├── App.jsx             # вся бизнес-логика + UI (~1MB из-за встроенных фото в base64)
    └── index.css           # директивы Tailwind
```

## Что внутри App.jsx

Один большой компонент-монолит:
- 10 кафе с реальными данными
- 30 блюд с КБЖУ, ингредиентами, целями (набор массы / похудение / энергия / восстановление и т.д.) и аллергенами
- Базовый заказ → корзина → оформление с Картой/Kaspi/Наличными → подтверждение
- Светлая / тёмная тема (определяется по системной)
- Фильтры по аллергенам
- Модалка детального просмотра блюда
- Адаптация под мобильный и веб
- 14 блюд с реальными фото (встроены как base64)

## Известные ограничения

- Все данные «вшиты» в код — для продакшна замените на запросы к API
- Фото встроены как base64 (~700KB в bundle). Для оптимизации лучше вынести в `public/photos/` и заменить data-URL на пути типа `/photos/bowl-salmon.jpg`
- Состояние корзины не сохраняется при обновлении страницы (нет localStorage / API)
