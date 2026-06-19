# Karolin Fuego

Простая статическая страница на Vite с автоматической публикацией в GitHub Pages.

## Локальный запуск

```bash
npm install
npm run dev
```

Production-сборка создаётся командой `npm run build` в каталоге `dist`.

## Публикация

Workflow `.github/workflows/deploy-pages.yml` запускается при каждом push в `main`.
В настройках репозитория откройте **Settings → Pages** и выберите **GitHub Actions** в качестве источника публикации.
