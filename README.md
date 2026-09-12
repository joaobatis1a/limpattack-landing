# LimpAttack Landing Page

**Site de divulgação do jogo LimpAttack** · HTML · CSS · JavaScript

[![Site no ar](https://img.shields.io/badge/site-online-FBBF24?style=flat-square)](https://limpattack.vercel.app)

Landing page estática do jogo [LimpAttack](https://github.com/joaobatis1a/limpattack), com apresentação do jogo, trailer e link pra download. Não é o jogo em si, só HTML, CSS e JS puro, sem build nem dependências.

🔗 **Site no ar:** [limpattack.vercel.app](https://limpattack.vercel.app)

![Captura de tela da landing page](docs/img/preview.png)

O site fica dentro da pasta `dist/`.

## Como rodar localmente

Três opções, da mais simples pra mais completa:

**1. Abrir direto no navegador**
Dá duplo clique em `dist/index.html`. Funciona pra ver o layout, mas alguns navegadores bloqueiam recursos (como o vídeo do trailer) quando o site é aberto via `file://`.

**2. Servidor local com Python (recomendado)**
```bash
cd dist
python3 -m http.server 8000
```
Acesse `http://localhost:8000`.

**3. Servidor local com Node.js**
```bash
cd dist
npx serve
```

## Como publicar

Qualquer serviço de hospedagem estática funciona (Vercel, Netlify, Cloudflare Pages, GitHub Pages), apontando pra pasta `dist/`.

## Estrutura

```
dist/
├── index.html      # marcação das seções da página
├── styles.css      # estilos, layout e animações
├── script.js       # navbar, galeria, contadores, FAQ, trailer
├── assets/         # imagens do jogo e vídeo do trailer
└── downloads/      # executável e guia em PDF
```

Detalhes de onde editar textos, cores e a galeria estão em [`dist/README.md`](dist/README.md).

## Autor

**João Batista da Silva Neto**
Desenvolvedor Front-End

- GitHub: [@joaobatis1a](https://github.com/joaobatis1a)
- LinkedIn: [joao-batista-silva-neto](https://linkedin.com/in/joao-batista-silva-neto)
- E-mail: [profissionalba1is1a@gmail.com](mailto:profissionalba1is1a@gmail.com)
