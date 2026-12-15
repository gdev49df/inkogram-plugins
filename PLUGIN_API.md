# Плагины Inkogram

Плагин — папка в `tdata/plugins/<id>/` с двумя файлами: `plugin.json` и `main.lua`.

## plugin.json

```json
{
  "id": "hello",
  "name": "Привет",
  "version": "1.0.0",
  "author": "gDev",
  "permissions": ["read_messages", "notify"]
}
```

`id` должен совпадать с именем папки.

## Права

| Право | Что даёт |
|---|---|
| `read_messages` | событие `message` (текст, название чата, исходящее или нет) |
| `modify_outgoing` | событие `before_send`: можно изменить текст перед отправкой |
| `notify` | `inkogram.notify(text)` |
| `storage` | `inkogram.store.get(key)` / `inkogram.store.set(key, value)` (строки, до 64 КБ) |

Закрытые паролем чаты плагинам не передаются никогда.

## API

```lua
inkogram.on("message", function(msg)
  -- msg.text, msg.chat_title, msg.outgoing
end)

inkogram.on("before_send", function(text)
  return text .. " ✓"   -- вернуть новый текст (или nil, чтобы не менять)
end)

inkogram.log("строка в журнал плагинов")
inkogram.notify("уведомление")
inkogram.store.set("key", "value")
local v = inkogram.store.get("key")
```

Доступны `string`, `table`, `math`, `utf8` и базовые функции Lua 5.4.
Нет `io`, `os`, `debug`, `require`, `load`; `string.rep` отключён.

## Ограничения

- 16 МБ памяти и 250 мс на одно срабатывание; при превышении плагин отключается.
- Ошибка в скрипте отключает плагин и записывается в журнал.
- Плагин запускается только после подтверждения пользователем; любое изменение файлов сбрасывает подтверждение.
