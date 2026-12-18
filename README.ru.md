# BC-250 Tweaks

**Превратите ASRock BC-250 в игровую машину одним скриптом.**

🌍 [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · **Русский**

## Быстрая установка

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Устанавливает настройки, Decky Loader и три плагина: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) и [Steamcord](https://github.com/Necrosiak/Steamcord). Затем `bc250-status` в любой момент покажет отчёт.

Основная проверенная система — Bazzite. Скрипт также определяет SteamOS, CachyOS/Arch, Fedora, Debian и их загрузчики, но без гарантий.

## Что он делает

- ⚡ **Настройки ядра, GPU и памяти** для BC-250 с любым загрузчиком
- 🎮 **Готовые игровые инструменты**: GameMode, MangoHud, vkBasalt, Proton-GE, низкая задержка звука
- 🛟 **Планировщик с низкой задержкой, который сам отключается**, если завис при прошлой загрузке
- 🔄 **Обновляется при каждой загрузке** из этого репозитория

## Документация

- [Все настройки подробно, заметки о железе и рекомендуемый параметр запуска](docs/TWEAKS.ru.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Ошибки и идеи

Откройте [issue](https://github.com/Necrosiak/bc250-tweaks/issues), указав систему и вывод `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Лицензия](LICENSE)

<sub>ИИ (Claude от Anthropic и Codex от OpenAI) используется для обратной разработки, программирования и документации, но не для графики и художественных текстов. Всё публикуемое проверяет человек, ответственность за результат несу я.</sub>
