# BC-250 Tweaks

**Transformar a ASRock BC-250 numa máquina de jogos, com um só script.**

🌍 [English](README.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Español](README.es.md) · [Italiano](README.it.md) · **Português** · [Nederlands](README.nl.md) · [Polski](README.pl.md) · [Русский](README.ru.md)

## Instalação rápida

```bash
curl -sL https://raw.githubusercontent.com/Necrosiak/bc250-tweaks/main/bootstrap.sh | sudo bash
```

Instala os ajustes, o Decky Loader e três plugins: [BC250 Toolkit](https://github.com/Necrosiak/bc250-toolkit-decky), [SkullKey](https://github.com/Necrosiak/SkullKey) e [Steamcord](https://github.com/Necrosiak/Steamcord). Depois, `bc250-status` mostra um relatório a qualquer momento.

O Bazzite é o alvo principal e testado. O script também deteta SteamOS, CachyOS/Arch, Fedora, Debian e o respetivo bootloader, sem garantia.

## O que faz

- ⚡ **Ajustes de kernel, GPU e memória** para a BC-250, com qualquer bootloader
- 🎮 **Ferramentas de jogo prontas**: GameMode, MangoHud, vkBasalt, Proton-GE, baixa latência de áudio
- 🛟 **Um escalonador de baixa latência que se desativa sozinho** se bloqueou o arranque anterior
- 🔄 **Atualiza-se em cada arranque** a partir deste repositório

## Documentação

- [Cada ajuste em detalhe, notas de hardware e opção de arranque recomendada](docs/TWEAKS.pt.md)
- [AMD BC-250 Docs](https://elektricm.github.io/amd-bc250-docs)
- [bc250.info](https://bc250.info)

## Erros e ideias

Abra uma [issue](https://github.com/Necrosiak/bc250-tweaks/issues) com o seu sistema e a saída de `bc250-status`.

---

[Ko-fi](https://ko-fi.com/nekyron) ☕ · [Licença](LICENSE)

<sub>A IA (Claude da Anthropic e Codex da OpenAI) é usada para engenharia reversa, desenvolvimento e documentação, não para arte nem escrita criativa. Uma pessoa revê tudo o que é publicado e o resultado é da minha responsabilidade.</sub>
