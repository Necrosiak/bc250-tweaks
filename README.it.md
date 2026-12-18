# BC-250 Tweaks

**Trasformare l'ASRock BC-250 in una macchina da gioco, con un solo script.**

🌍 [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · **Italiano** · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Installazione rapida

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Installa le ottimizzazioni, Decky Loader e tre plugin: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) e [Steamcord](https://github.com/Necrosiak/Steamcord). Poi `bc250-status` mostra un rapporto in qualsiasi momento.

Bazzite è il sistema principale e testato. Lo script rileva anche SteamOS, CachyOS/Arch, Fedora, Debian e i loro bootloader, senza garanzie.

## Cosa fa

- ⚡ **Impostazioni di kernel, GPU e memoria** per la BC-250, con qualsiasi bootloader
- 🎮 **Strumenti di gioco pronti**: GameMode, MangoHud, vkBasalt, Proton-GE, bassa latenza audio
- 🛟 **Uno scheduler a bassa latenza che si disattiva da solo** se ha bloccato l'avvio precedente
- 🔄 **Si aggiorna a ogni avvio** da questo repository

## Documentazione

- [Ogni ottimizzazione in dettaglio, note hardware e opzione di avvio consigliata](docs/TWEAKS.it.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Bug e idee

Aprite una [issue](https://github.com/Necrosiak/bc250-tweaks/issues) con il vostro sistema e l'output di `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Licenza](LICENSE)

<sub>L'IA (Claude di Anthropic e Codex di OpenAI) è usata per reverse engineering, sviluppo e documentazione, non per arte o scrittura creativa. Una persona controlla tutto ciò che viene pubblicato e il risultato è sotto la mia responsabilità.</sub>
