# Каталог плагинов Inkogram

Отсюда клиент [Inkogram](https://github.com/gdev49df/inkogram) берёт список плагинов (`index.json`).
Как написать плагин: [PLUGIN_API.md](PLUGIN_API.md).

## Как добавить плагин

1. Положите файл `<id>.inkplugin` в папку `plugins/`.
2. Добавьте запись в `index.json`:

```json
{
  "id": "hello",
  "name": "Привет",
  "version": "1.0.0",
  "author": "ваше имя",
  "description": "Короткое описание",
  "permissions": ["read_messages", "notify"],
  "size": 1234,
  "date": "2026-12-15",
  "url": "https://raw.githubusercontent.com/gdev49df/inkogram-plugins/main/plugins/hello.inkplugin",
  "sha256": "<sha256 файла .inkplugin>"
}
```

3. Откройте pull request.

Клиент сверяет `sha256` перед установкой, показывает права плагина и запускает его только после подтверждения пользователя. Ссылка `url` должна быть `https`.

## Требования

- `id`: строчные латинские буквы, цифры, `_` и `-`, до 40 символов;
- в пакете только `plugin.json` и `main.lua`;
- плагины с обфускацией, обращением к чужим данным или скрытой отправкой данных не принимаются.
