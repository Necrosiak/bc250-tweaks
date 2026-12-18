# BC-250 Tweaks

**Zmień ASRock BC-250 w maszynę do gier jednym skryptem.**

🌍 [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · **Polski** · [Русский](README.ru.md)

## Szybka instalacja

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Instaluje poprawki, Decky Loader i trzy wtyczki: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) i [Steamcord](https://github.com/Necrosiak/Steamcord). Potem `bc250-status` w każdej chwili pokaże raport.

Główny, testowany system to Bazzite. Skrypt wykrywa też SteamOS, CachyOS/Arch, Fedorę, Debiana i ich bootloadery, bez gwarancji.

## Co robi

- ⚡ **Ustawienia jądra, GPU i pamięci** dla BC-250, z każdym bootloaderem
- 🎮 **Gotowe narzędzia do gier**: GameMode, MangoHud, vkBasalt, Proton-GE, niskie opóźnienie dźwięku
- 🛟 **Planista o niskim opóźnieniu, który sam się wyłącza**, jeśli zawiesił poprzedni start
- 🔄 **Aktualizuje się przy każdym starcie** z tego repozytorium

## Dokumentacja

- [Każda poprawka szczegółowo, uwagi sprzętowe i zalecana opcja uruchamiania](docs/TWEAKS.pl.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Błędy i pomysły

Otwórz [issue](https://github.com/Necrosiak/bc250-tweaks/issues), podając system i wynik `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Licencja](LICENSE)

<sub>AI (Claude od Anthropic i Codex od OpenAI) służy do inżynierii wstecznej, programowania i dokumentacji, nie do grafiki ani twórczego pisania. Wszystko, co publikuję, sprawdza człowiek, a za wynik odpowiadam ja.</sub>
