# BC-250 Tweaks

**Turn the ASRock BC-250 into a gaming machine, with one script.**

🌍 **English** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Quick install (fresh setup)

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

It installs the tweaks, Decky Loader and three plugins: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) and [Steamcord](https://github.com/Necrosiak/Steamcord). Then run `bc250-status` at any time for a health report.

Bazzite is the main, tested target. The script also detects SteamOS, CachyOS/Arch, Fedora, Debian and their bootloaders, on a best-effort basis.

## What it does

- ⚡ **Kernel, GPU and memory settings** for the BC-250, whatever the bootloader
- 🎮 **Gaming tools ready to use**: GameMode, MangoHud, vkBasalt, Proton-GE, low audio latency
- 🛟 **A low-latency scheduler that turns itself off** if it froze the previous boot
- 🔄 **Updates itself at every boot** from this repository

## Documentation

- [Every tweak in detail, hardware notes and recommended launch option](docs/TWEAKS.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Bugs and ideas

Open an [issue](https://github.com/Necrosiak/bc250-tweaks/issues) with your system and the output of `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [License](LICENSE)

<sub>AI (Claude by Anthropic and Codex by OpenAI) is used for reverse engineering, development and documentation, not for art or creative writing. A human reviews everything released, and the results are my responsibility.</sub>
