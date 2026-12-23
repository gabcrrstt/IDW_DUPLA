<h1 align="center">⏲️ Focus Timer</h1>

<p align="center">Temporizador estilo Pomodoro (começa em 25:00) com sons ambiente e tema claro/escuro.</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/UNIR%20·%20IDW%20(dupla)-2e8b57?style=flat-square" alt="UNIR · IDW (dupla)"/>
</p>

<details>
<summary>🇺🇸 English summary</summary>

A focus timer web app built as a pair assignment for the Introduction to Web Development (IDW) class at UNIR. The timer starts at 25:00 and has play, stop, add-time and subtract-time buttons. Four looping ambient sounds (forest, rain, coffee shop, fireplace) can be selected with volume controls, and the page toggles between dark and light themes. It uses plain HTML, CSS and ES-module JavaScript.

</details>

## 📌 Sobre

Trabalho em dupla de **IDW** (Introdução ao Desenvolvimento Web, UNIR). A página se chama *FocusTimer*: um cronômetro regressivo para sessões de foco, com sons de fundo para escolher.

## ✨ O que tem aqui

- Cronômetro com minutos e segundos (inicial 25:00) e botões de iniciar, parar, adicionar e subtrair tempo.
- Quatro cartões de som ambiente: floresta, chuva, cafeteria e lareira, em loop, com controle de volume.
- Alternância entre tema escuro e claro (botões de sol e lua).
- Som de aviso ao fim do tempo (`TimeEnd`).

| Arquivo | O que faz |
|---|---|
| `index.html` | Estrutura da página |
| `style.css` | Estilos e temas |
| `scripts/index.js` | Ponto de entrada |
| `scripts/display.js` | Contagem do tempo e exibição |
| `scripts/events.js` | Alternância de cartões selecionados e de tema |
| `scripts/cards.js` | Ação de cada cartão de som |
| `scripts/sound.js` | Reprodução e volume dos áudios |
| `scripts/elements.js` | Referências aos elementos da página |
| `assets/` | Áudios `.wav` (floresta, chuva, cafeteria, lareira) |

## 🛠 Tecnologias

- HTML5, CSS3
- JavaScript com módulos ES
- Fonte Roboto (Google Fonts)

## ▶ Como rodar

Como os scripts usam módulos ES, sirva a pasta por um servidor local, por exemplo:

```bash
python3 -m http.server 8000
```

e abra `http://localhost:8000`.

## 📂 Estrutura

```text
IDW_DUPLA/
├── index.html
├── style.css
├── scripts/
├── assets/            # áudios .wav
└── IDW_DUPLA.sqlproj  # arquivo de projeto SQL, sem relação com a página
```

## 👩‍💻 Autora

Feito por **Gabrielly Cristine** · [portfólio](https://gabcrrstt.github.io/) · [GitHub](https://github.com/gabcrrstt)
