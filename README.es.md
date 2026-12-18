# BC-250 Tweaks

**Convertir la ASRock BC-250 en una máquina de juego, con un solo script.**

🌍 [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · **Español** · [Italiano](README.it.md) · [Português](README.pt.md) · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Instalación rápida

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Instala los ajustes, Decky Loader y tres plugins: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) y [Steamcord](https://github.com/Necrosiak/Steamcord). Después, `bc250-status` muestra un informe en cualquier momento.

Bazzite es el objetivo principal y probado. El script también detecta SteamOS, CachyOS/Arch, Fedora, Debian y su gestor de arranque, sin garantía.

## Qué hace

- ⚡ **Ajustes de kernel, GPU y memoria** para la BC-250, con cualquier gestor de arranque
- 🎮 **Herramientas de juego listas**: GameMode, MangoHud, vkBasalt, Proton-GE, baja latencia de audio
- 🛟 **Un planificador de baja latencia que se desactiva solo** si bloqueó el arranque anterior
- 🔄 **Se actualiza en cada arranque** desde este repositorio

## Documentación

- [Cada ajuste en detalle, notas de hardware y opción de lanzamiento recomendada](docs/TWEAKS.es.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Errores e ideas

Abra una [issue](https://github.com/Necrosiak/bc250-tweaks/issues) con su sistema y la salida de `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Licencia](LICENSE)

<sub>La IA (Claude de Anthropic y Codex de OpenAI) se usa para ingeniería inversa, desarrollo y documentación, no para arte ni escritura creativa. Una persona revisa todo lo que se publica y el resultado es responsabilidad mía.</sub>
