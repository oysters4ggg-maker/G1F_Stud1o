# G1F_Stud1o 2.3

[Русский](#русский) · [English](#english) · [CHANGELOG](CHANGELOG.md) · [MIT License](LICENSE)

## Русский

**G1F_Stud1o** — автономный редактор GIF с русским интерфейсом в стиле Android 2.3–4.0 (Gingerbread и Holo). В одном HTML-файле можно проверить коллекцию GIF, подогнать анимации под ограничения форума или сделать GIF из видео.

**[Открыть в браузере](https://oysters4ggg-maker.github.io/G1F_Stud1o/)** · [Скачать index.html](https://github.com/oysters4ggg-maker/G1F_Stud1o/raw/refs/heads/main/index.html)

### Запуск без интернета

Сохраните `index.html` на устройство и откройте его в современном браузере с включённым JavaScript. Если вместо загрузки показан исходный код, откройте [index.html на GitHub](index.html) и нажмите **Download raw file**. Установка и локальный сервер не нужны.

Приложение обрабатывает файлы в браузере, не отправляет их в сеть и не изменяет оригиналы. В нём нет аналитики, регистрации и внешних библиотек.

### Как пользоваться

1. **Проверка.** Перетащите GIF в окно приложения. Выберите профиль «Форум» (до 800 × 800 пикселей и 360 кадров), Supernova (480 × 480 и 180 кадров) или задайте свои ограничения. В карточках видны размеры, число кадров, длительность и FPS.
2. **Оптимизация.** Выберите палитру на 64, 128 или 256 цветов. Обработайте один файл или нажмите «Оптимизировать неподходящие». Скачайте результаты по отдельности или в ZIP.
3. **Монтаж.** Нажмите «Добавить в редактор» в карточках нужных GIF. Для каждого фрагмента можно оставить или удалить диапазон кадров, выбрать область изображения и изменить порядок фрагментов. Затем нажмите «Собрать GIF».
4. **Видео → GIF.** Выберите локальное видео, задайте начало, конец, FPS и размеры. Нажмите «Создать GIF». Результат можно скачать, добавить в коллекцию или открыть в редакторе.

Поддержка видео зависит от кодеков браузера. GIF не содержит звука. Большие анимации требуют много памяти, а пересчёт палитры может изменить цвета. После оптимизации файл не всегда становится меньше.

### Публикация

В настройках репозитория выберите **Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save**. GitHub Pages будет автоматически публиковать изменения из `main`. Файл `.nojekyll` отключает обработку Jekyll.

## English

**G1F_Stud1o** is a single-file GIF editor with a Russian interface inspired by Android 2.3–4.0 (Gingerbread and Holo). Check a GIF collection against forum limits, edit animations or turn a video clip into a GIF.

**[Open in browser](https://oysters4ggg-maker.github.io/G1F_Stud1o/)** · [Download index.html](https://github.com/oysters4ggg-maker/G1F_Stud1o/raw/refs/heads/main/index.html)

### Run offline

Save `index.html` to your device and open it in a modern browser with JavaScript enabled. If the link displays source code, open [index.html on GitHub](index.html) and click **Download raw file**. No installation or local server is required.

The app processes files in your browser without uploading them or modifying the originals. It has no analytics, accounts or external libraries.

### How to use

1. **Check GIFs.** Drop files onto the page. Choose **Форум** (up to 800 × 800 pixels and 360 frames), **Supernova** (480 × 480 and 180 frames) or set custom limits. Each card shows dimensions, frame count, duration and FPS.
2. **Optimize.** Select a 64-, 128- or 256-color palette. Process a single GIF or click **Оптимизировать неподходящие** to process all GIFs over the limits. Download results individually or as a ZIP archive.
3. **Edit and merge.** Click **Добавить в редактор** on each GIF you want to use. Keep or remove a frame range, crop each clip and rearrange clips. Click **Собрать GIF** to export.
4. **Convert video.** Under **Видео → GIF**, select a local video, set the start and end times, FPS and dimensions, then click **Создать GIF**. Download the GIF, add it to the collection or send it to the editor.

Video support depends on browser codecs. GIFs have no audio. Large animations can use substantial memory. Palette conversion may change colors, and optimization does not guarantee a smaller file.

### Publishing

In the repository, select **Settings → Pages → Deploy from a branch → `main` → `/(root)` → Save**. GitHub Pages automatically publishes changes pushed to `main`. The `.nojekyll` file disables Jekyll processing.
