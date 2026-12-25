# openwrt-podkop-rules

Списки доменов и подсетей для использования с [Podkop](https://github.com/itdoginfo/podkop) на OpenWrt.

## Файлы

- `domains.lst` — список доменов (и комментарии-секции) для маршрутизации трафика через Podkop.
- `subnets.lst` — список CIDR-подсетей для маршрутизации трафика через Podkop.

## Использование

1. Установите Podkop на OpenWrt (см. репозиторий [itdoginfo/podkop](https://github.com/itdoginfo/podkop)).
2. В настройках Podkop укажите URL-адреса списков:

   - Домены:
     ```
     https://raw.githubusercontent.com/eEkcoffEe/openwrt-podkop-rules/refs/heads/main/domains.lst
     ```
   - Подсети:
     ```
     https://raw.githubusercontent.com/eEkcoffEe/openwrt-podkop-rules/refs/heads/main/subnets.lst
     ```

3. Обновите списки в Podkop и примените настройки.

## Формат

- Строки, начинающиеся с `//`, являются комментариями и разделяют списки на секции (например `// GitHub`, `// Telegram`).
- Пустые строки игнорируются.
- Домены указываются по одному на строку.
- Подсети указываются в нотации CIDR (например `149.154.164.0/22`).

## Лицензия

Распространяется «как есть». Используйте на свой страх и риск.
