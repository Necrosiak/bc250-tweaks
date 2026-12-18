# BC-250 Tweaks

**Van de ASRock BC-250 een gamemachine maken, met één script.**

🌍 [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · **Nederlands** · [Polski](README.pl.md) · [Русский](README.ru.md)

## Snelle installatie

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Installeert de tweaks, Decky Loader en drie plugins: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) en [Steamcord](https://github.com/Necrosiak/Steamcord). Daarna toont `bc250-status` op elk moment een statusrapport.

Bazzite is het geteste hoofddoel. Het script herkent ook SteamOS, CachyOS/Arch, Fedora, Debian en hun bootloader, zonder garantie.

## Wat het doet

- ⚡ **Kernel-, GPU- en geheugeninstellingen** voor de BC-250, met elke bootloader
- 🎮 **Gametools klaar voor gebruik**: GameMode, MangoHud, vkBasalt, Proton-GE, lage audiolatentie
- 🛟 **Een scheduler met lage latentie die zichzelf uitschakelt** als hij de vorige start liet vastlopen
- 🔄 **Werkt zichzelf bij elke start bij** vanuit deze repository

## Documentatie

- [Elke tweak in detail, hardwarenotities en aanbevolen startoptie](docs/TWEAKS.nl.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Bugs en ideeën

Open een [issue](https://github.com/Necrosiak/bc250-tweaks/issues) met uw systeem en de uitvoer van `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Licentie](LICENSE)

<sub>AI (Claude van Anthropic en Codex van OpenAI) wordt gebruikt voor reverse engineering, ontwikkeling en documentatie, niet voor kunst of creatief schrijven. Een mens controleert alles wat verschijnt, en ik ben verantwoordelijk voor het resultaat.</sub>
