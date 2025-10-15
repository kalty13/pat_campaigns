
# Viz: LTV D10 vs ROAS D10 (Interactive)

Это минимальный пакет для публикации на **GitHub Pages**.

## Быстрый старт (через веб-интерфейс GitHub)

1. Создай **public** репозиторий, например `viz-demo`.
2. Загрузите файлы из этого архива (как есть) в корень репозитория — должны лежать `index.html` и `README.md`.
3. Открой **Settings → Pages**.
4. В блоке **Build and deployment** выбери:
   - **Source**: *Deploy from a branch*
   - **Branch**: `main`
   - **Folder**: `/root`
   Нажми **Save**.
5. Через минуту страница будет доступна по адресу:
   `https://<ваш_ник>.github.io/<имя_репозитория>/`

## Альтернатива: публикация с папки `/docs`
Если положишь `index.html` в папку `docs`, выбери в Pages **Folder: /docs**.

## Публикация через git (локально)

```bash
# распакуй архив и перейди в папку с файлами
git init
git add index.html README.md
git commit -m "Publish viz to GitHub Pages"

# создаём репозиторий на GitHub (через GitHub CLI; иначе создайте вручную на сайте)
gh repo create viz-demo --public --source=. --remote=origin --push

# включаем Pages: Settings → Pages → Deploy from a branch → main / root
```

## Примечания
- Файл `index.html` уже подключает Plotly через CDN — ничего дополнительно не нужно.
- Репозиторий должен быть **public**, иначе Pages не отдаст сайт.
- Можно привязать собственный домен в **Settings → Pages → Custom domain**.
