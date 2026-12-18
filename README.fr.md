# BC-250 Tweaks

**Faire de l'ASRock BC-250 une machine de jeu, avec un seul script.**

🌍 [English](README.md) · **Français** · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Installation rapide

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Cette commande installe les réglages, Decky Loader et trois plugins : [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) et [Steamcord](https://github.com/Necrosiak/Steamcord). Ensuite, `bc250-status` affiche un bilan à tout moment.

Bazzite est la cible principale, testée. Le script détecte aussi SteamOS, CachyOS/Arch, Fedora, Debian et leur chargeur de démarrage, sans garantie.

## Ce que ça fait

- ⚡ **Réglages noyau, GPU et mémoire** pour la BC-250, quel que soit le chargeur de démarrage
- 🎮 **Outils de jeu prêts à l'emploi** : GameMode, MangoHud, vkBasalt, Proton-GE, latence audio réduite
- 🛟 **Un ordonnanceur à faible latence qui se désactive seul** s'il a figé le démarrage précédent
- 🔄 **Se met à jour à chaque démarrage** depuis ce dépôt

## Documentation

- [Chaque réglage en détail, notes matériel et option de lancement conseillée](docs/TWEAKS.fr.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Bugs et idées

Ouvrez une [issue](https://github.com/Necrosiak/bc250-tweaks/issues) avec votre système et le résultat de `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Licence](LICENSE)

<sub>L'IA (Claude d'Anthropic et Codex d'OpenAI) sert à la rétro-ingénierie, au développement et à la documentation, pas à l'art ni à l'écriture créative. Un humain relit tout ce qui est publié, et le résultat reste sous ma responsabilité.</sub>
