# Публикация сайта через GitHub Pages

Сайт уже готов к публикации: файл `index.html` содержит все картинки внутри себя (base64), поэтому GitHub Pages не требует загрузки папки `assets`.

## Вариант 1: через сайт GitHub

1. Зайди на https://github.com и создай аккаунт, если его нет.
2. Нажми **New repository**.
3. Название репозитория, например: `private-driver`.
4. Сделай репозиторий **Public** (иначе сайт будет доступен только тебе).
5. Не ставь галочки «Initialize with README», .gitignore и license — можно оставить пустым.
6. Нажми **Create repository**.
7. В репозитории нажми **uploading an existing file** и загрузи файл `index.html` из этой папки.
8. Нажми **Commit changes**.
9. Зайди в **Settings → Pages**.
10. В разделе **Build and deployment**:
    - Source: **Deploy from a branch**
    - Branch: выбери `main` и `/ (root)`
11. Сохрани. Через 1–3 минуты сайт будет доступен по адресу:

```
https://ТВОЙ_ЛОГИН.github.io/private-driver/
```

Если репозиторий называется иначе, замени `private-driver` на его имя.

## Вариант 2: через терминал

Вместо загрузки файла через сайт можно выполнить:

```bash
cd "/Users/Pasha/Documents/Проект по умолчанию/private-driver"

git init
git add index.html
git commit -m "Add private driver site"
git branch -M main
git remote add origin https://github.com/ТВОЙ_ЛОГИН/private-driver.git
git push -u origin main
```

Потом включи GitHub Pages в Settings → Pages, как описано выше.

## Важно

- Кастомный домен не нужен — адрес вида `github.io` работает бесплатно.
- Обновления сайта: загрузи новый `index.html` в репозиторий или сделай `git add`, `git commit`, `git push`.
- Контактные данные в сайте пока заглушки: телефон, Telegram и email нужно заменить на реальные перед публикацией.
