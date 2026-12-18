# BC-250 Tweaks

**Die ASRock BC-250 mit einem Skript zur Spielemaschine machen.**

🌍 [English](README.md) · [Français](README.fr.md) · **Deutsch** · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Schnellinstallation

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Installiert die Tweaks, Decky Loader und drei Plugins: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) und [Steamcord](https://github.com/Necrosiak/Steamcord). Danach zeigt `bc250-status` jederzeit einen Zustandsbericht.

Bazzite ist das getestete Hauptziel. Das Skript erkennt auch SteamOS, CachyOS/Arch, Fedora, Debian und deren Bootloader, ohne Gewähr.

## Was es macht

- ⚡ **Kernel-, GPU- und Speichereinstellungen** für die BC-250, mit jedem Bootloader
- 🎮 **Gaming-Werkzeuge startklar**: GameMode, MangoHud, vkBasalt, Proton-GE, niedrige Audiolatenz
- 🛟 **Ein Scheduler mit niedriger Latenz, der sich selbst abschaltet**, wenn er beim letzten Start hing
- 🔄 **Aktualisiert sich bei jedem Start** aus diesem Repository

## Dokumentation

- [Alle Tweaks im Detail, Hardware-Hinweise und empfohlene Startoption](docs/TWEAKS.de.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Fehler und Ideen

Öffnen Sie ein [Issue](https://github.com/Necrosiak/bc250-tweaks/issues) mit Ihrem System und der Ausgabe von `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Lizenz](LICENSE)

<sub>KI (Claude von Anthropic und Codex von OpenAI) wird für Reverse Engineering, Entwicklung und Dokumentation genutzt, nicht für Kunst oder kreative Texte. Alles Veröffentlichte wird von einem Menschen geprüft, und ich trage die Verantwortung dafür.</sub>
