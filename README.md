<picture>
  <source media="(prefers-color-scheme: dark)" srcset="lumos-on-dark.svg">
  <img src="lumos-on-light.svg" width="220" alt="Lumos">
</picture>

# Lumos — QA Toolkit

[Последняя версия · Latest release](https://github.com/MiroxateDev/lumos-qa-toolkit-releases/releases/latest) · [Lumos.zip](https://github.com/MiroxateDev/lumos-qa-toolkit-releases/releases/latest/download/Lumos.zip) · [История · Changes](https://github.com/MiroxateDev/lumos-qa-toolkit-releases/releases)

## Установка в Chrome

Lumos помогает сравнивать экраны, делать полноразмерные снимки, проверять стили, моделировать ответы API и готовить отчёты об ошибках.

1. В стабильном выпуске откройте Assets и скачайте **Lumos.zip**. Архивы Source code содержат документацию. До первого выпуска ссылки на скачивание возвращают 404.
2. Сравните SHA-256 файла с Lumos.zip.sha256 в том же выпуске. При несовпадении остановитесь. Распакуйте архив в постоянное место. Внутри одна папка **Lumos QA Toolkit**.
3. Откройте chrome://extensions, включите режим разработчика, нажмите «Загрузить распакованное расширение» и выберите **Lumos QA Toolkit**. В ней должен находиться `manifest.json`.

### Обновление

Откройте «Настройки → Обновления». Нажмите «Проверить наличие обновления». Если доступна новая версия, скачайте **Lumos.zip**.

Сохраните работу и сделайте резервную копию файлов расширения. Распакуйте архив отдельно. Скопируйте **содержимое** папки **Lumos QA Toolkit** в прежнюю папку расширения с заменой файлов. Путь к `manifest.json` должен остаться прежним. В том же профиле нажмите ↻ на карточке расширения в chrome://extensions. Не удаляйте расширение. Описание изменений есть в каждом выпуске.

## Install in Chrome

Compare viewports, capture full pages, inspect styles, mock API responses and prepare bug reports.

1. Choose **Lumos.zip** under Assets in the latest stable release. Source code archives contain documentation. Download links return 404 until the first release.
2. Match the file’s SHA-256 against Lumos.zip.sha256 from that release before extracting to a permanent folder.
3. Open chrome://extensions, enable Developer mode, select Load unpacked and choose **Lumos QA Toolkit**, the single folder in the ZIP containing `manifest.json`.

### Update

Open Settings → Updates. Select “Check for updates”. If a new version is available, download **Lumos.zip**.

Save your work and back up the files. Extract separately. Copy only the **contents** of **Lumos QA Toolkit** into the original extension folder, replacing existing files. Keep the same `manifest.json` path. Click ↻ on the extension card in chrome://extensions in the same profile. Never uninstall during an update. Each release includes change notes.
