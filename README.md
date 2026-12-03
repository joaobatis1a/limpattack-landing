# LimpAttack Landing Page

**Site de divulgação do jogo LimpAttack, todo em pixel art** · HTML · CSS · JavaScript

[![Site no ar](https://img.shields.io/badge/site-online-FBBF24?style=flat-square)](https://limpattack.vercel.app)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-3675B8?style=flat-square)](LICENSE)

Landing page do [LimpAttack](https://github.com/joaobatis1a/limpattack), um RPG sobre higiene para crianças de 6 a 10 anos. A página apresenta o jogo, explica como ele funciona com uma mini-batalha jogável e oferece o download para Windows. É um site estático: um único `index.html` com HTML, CSS e JavaScript puros, sem framework e sem build.

🔗 **Site no ar:** [limpattack.vercel.app](https://limpattack.vercel.app)
📦 **Download do jogo:** [LimpAttack.exe](https://limpattack.vercel.app/downloads/LimpAttack.exe) (Windows 64 bits, 42 MB)

![Topo da landing page do LimpAttack: a raposa Nala correndo por uma vila noturna em pixel art, com a caixa de diálogo "Você vem comigo?"](docs/img/preview.png)

## Seções da página

1. **Hero.** A raposa Nala corre por uma vila noturna com cenário em parallax (montanhas, floresta e casas em velocidades diferentes) e chão de grama em loop. Uma caixa de diálogo de RPG oferece duas escolhas: "Vamos! · Baixar para Windows" e "Quero ver antes · Trailer".
2. **Trailer e download.** O trailer oficial (1:15, todo em pixel art) toca numa tela com player próprio em pixel: botão de play, barra de progresso em degraus, tempo e tela cheia. Uma Bactéria de Resfriado fica espirrando em cima da tela. Logo abaixo fica a barra de download: o `LimpAttack.exe` e a Mentoria para responsáveis em PDF. Este é o único lugar da página com os arquivos, e o hero leva até ele.
3. **Sobre o jogo.** Uma mini-batalha por turnos que o visitante joga. Três germes do jogo (Cárie, Mão Podre e Caspa no Cabelo) aparecem com o HP, um golpe e o dano reais do `battleData.py` do jogo. O visitante escolhe um hábito; os multiplicadores de eficácia também são os do jogo (4x quando é o hábito certo). Depois dos três, a tela se fecha em blocos e revela um "PARABÉNS!".
4. **Equipe.** Uma sala de créditos inspirada no último mapa do jogo: placas com o nome de cada integrante, e a Nala corre de placa em placa mostrando cargo, contribuições e redes sociais.
5. **FAQ.** Lista de perguntas que abre e fecha, uma resposta por vez.
6. **Rodapé "CONTINUAR?".** Tela de fim de jogo de fliperama, com as escolhas "SIM · Ver o trailer" e "NÃO · Voltar ao topo", placar com o resultado da equipe, links das seções e contato.

## Decisões de design

- **Pixel art em tudo.** Bordas, sombras, botões e ícones são desenhados com `box-shadow` em degraus e SVG com `shape-rendering="crispEdges"`. As imagens usam `image-rendering: pixelated`.
- **Paleta amarelo + azul noturno.** Amarelo `#FEC834` para destaque e azul `#0E2440` como fundo, com tons intermediários de azul.
- **Fonte Pixelify Sans**, carregada do Google Fonts.
- **Sprites reais do jogo.** A Nala, os germes e os retratos vêm dos arquivos do LimpAttack.
- **Palcos de 1280 px escalados.** Cada seção é desenhada em um palco fixo e escalada para caber na tela.
- **Layout próprio para celular.** Abaixo de 760 px de largura, as seções trocam para um palco vertical de 420 px, e a navbar vira logo + botão MENU.
- **Navbar que se solta.** No topo, logo e links ficam colados ao cenário. Ao rolar, cada peça salta do fundo, a borda amarela se desenha em degraus e saem faíscas dos cantos. Ao voltar ao topo, elas colam de novo.
- **Movimento reduzido.** Com `prefers-reduced-motion` ativado no sistema, as animações ficam paradas e a navbar troca de estado sem animação.
- **Logo** em pixel art 16x16 (uma escova de dentes em forma de espada), usada na navbar, no favicon, nos ícones de app (`site.webmanifest`) e no ícone do executável do jogo.

## Stack

- **HTML, CSS e JavaScript puros**, tudo dentro de `dist/index.html`
- **[Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans)** via Google Fonts
- **[Vercel](https://vercel.com)** para hospedagem
- Sem framework, sem dependências, sem etapa de build

## Como rodar localmente

O site fica na pasta `dist/`. Escolha uma das opções:

**1. Servidor local com Python (recomendado)**

```bash
cd dist
python -m http.server 8000
```

Acesse `http://localhost:8000`. Em Linux e macOS o comando pode ser `python3`.

**2. Servidor local com Node.js**

```bash
cd dist
npx serve
```

**3. Abrir direto no navegador**

Dê dois cliques em `dist/index.html`. Funciona para ver o layout, mas o servidor local é mais fiel ao site publicado.

## Deploy

O site é publicado na Vercel a partir da branch `main`, servindo a pasta `dist/` como site estático. Cada push na `main` gera um novo deploy. Qualquer outra hospedagem estática (Netlify, Cloudflare Pages, GitHub Pages) também funciona apontando para `dist/`.

## Estrutura

```
limpattack-landing/
├── dist/                        # o site publicado
│   ├── index.html               # página inteira: marcação, estilos e scripts
│   ├── favicon.ico              # favicon 16 a 64 px
│   ├── site.webmanifest         # nome, cores e ícones para instalar como app
│   ├── assets/                  # logo, ícones, sprites do jogo e fotos da equipe
│   └── downloads/
│       ├── LimpAttack.exe       # jogo para Windows
│       └── Guia_Mentoria_LimpAttack_PC.pdf
├── docs/img/preview.png         # captura usada neste README
├── padrão de README.md          # guia e modelo dos meus READMEs
└── LICENSE
```

## Créditos

LimpAttack é um projeto acadêmico de 4 estudantes que ficou em **1º lugar entre 8 equipes**:

- **Arthur Guilherme**: CEO e dev full-stack
- **Guilherme Araujo**: CTO e dev back-end
- **João Batista**: designer de produto e UX/UI, mecânicas de jogo, trailer oficial e esta landing page
- **Pedro Bezerra**: gerente de projeto e dev front-end

Os sprites usados na página vêm do [repositório do jogo](https://github.com/joaobatis1a/limpattack). Veja lá os créditos completos.

## Autor

**João Batista Neto**
Desenvolvedor Front-End

- GitHub: [@joaobatis1a](https://github.com/joaobatis1a)
- LinkedIn: [joao-batista-silva-neto](https://linkedin.com/in/joao-batista-silva-neto)
- E-mail: [profissionalba1is1a@gmail.com](mailto:profissionalba1is1a@gmail.com)

## Licença

O código deste site é distribuído sob a licença MIT. Veja [LICENSE](LICENSE).
