# PlayGround

<!-- omgithub:readme:start -->
## 🚀 Build, play, and remix with OMGithub

**Created using [OMGithub.com](https://go.ondev.store/).**

[![OMGithub](https://img.shields.io/badge/OMGithub-Open%20project-orange?style=for-the-badge)](https://go.ondev.store/djiddiididdjdjdj-del/PlayGround)
[![GitHub](https://img.shields.io/badge/GitHub-Source-181717?logo=github&style=for-the-badge)](https://github.com/djiddiididdjdjdj-del/PlayGround)

- 🎮 [Open the project](https://go.ondev.store/djiddiididdjdjdj-del/PlayGround).
- ✨ [Remix this project](https://go.ondev.store/djiddiididdjdjdj-del/PlayGround?remix=1).
- 💻 [Explore the source](https://github.com/djiddiididdjdjdj-del/PlayGround).
- 🛠️ [Check build runs](https://github.com/djiddiididdjdjdj-del/PlayGround/actions).
- 🐛 [Report an issue](https://github.com/djiddiididdjdjdj-del/PlayGround/issues).
- 👤 [Explore the creator's projects](https://go.ondev.store/djiddiididdjdjdj-del).
- 🌍 [Create with OMGithub](https://go.ondev.store/).
<!-- omgithub:readme:end -->

## Philosopher Stickman

A aventura é uma aplicação web responsiva, feita para jogar no navegador do Android ou do desktop. Ela não depende de imagens, fontes, bibliotecas ou áudio externos:

- quatro capítulos com escolhas, rotas, FAILs e finais ramificados;
- ilustrações Stickman em SVG e efeitos sonoros gerados com Web Audio;
- legendas em português, narração opcional por Speech Synthesis e controles de toque;
- Museu dos Desastres, conquistas, seleção de capítulos e progresso salvo em `localStorage`;
- quatro pistas desbloqueiam o `FINAL IMPOSSÍVEL` naturalmente ao avançar pelos capítulos;
- `manifest.webmanifest` e `icon.svg` permitem instalar a experiência como PWA no Android (menu **Adicionar à tela inicial**).

### Executar localmente

Sirva a pasta por HTTP para que o manifest seja reconhecido:

```bash
python3 -m http.server 3002
```

Depois abra `http://localhost:3002/`. O jogo também pode ser iniciado pelos scripts `start.sh` e `capture.sh` quando o ambiente OMGithub fornecer `RUNTIME_DIR`.

