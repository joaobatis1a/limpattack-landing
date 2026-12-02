# Padrão de README

Guia e modelo para os READMEs dos meus repositórios. Copie este arquivo para o projeto novo, siga as seções na ordem e apague o que não se aplica.

## Sumário

1. [Regras gerais](#1-regras-gerais)
2. [Ordem das seções](#2-ordem-das-seções)
3. [O que vai em cada seção](#3-o-que-vai-em-cada-seção)
4. [Badges](#4-badges)
5. [Projetos em equipe e "minha atuação"](#5-projetos-em-equipe-e-minha-atuação)
6. [Passos de execução e build que funcionam](#6-passos-de-execução-e-build-que-funcionam)
7. [Modelo para copiar](#7-modelo-para-copiar)
8. [Checklist final](#8-checklist-final)

## 1. Regras gerais

- **Idioma:** português do Brasil. Termos técnicos consagrados (build, deploy, sprite, front-end) podem ficar em inglês.
- **Sem travessão (—).** Use ponto, vírgula, dois-pontos ou parênteses.
- **Frases curtas.** Uma ideia por frase. Parágrafos de no máximo 3 ou 4 linhas.
- **Só fatos reais.** Números, prêmios, tamanhos de arquivo, versões e comandos precisam ser conferidos no código ou no histórico. Se não deu para confirmar, não escreva.
- **Captura de tela** sempre em `docs/img/preview.png`, logo depois dos links principais.
- **Nome do autor:** João Batista Neto.
- **Contato:** só o e-mail profissional `profissionalba1is1a@gmail.com`.
- **Emojis:** no máximo um por linha e só como marcador visual de links ou de status (🔗 site, 📦 download, ✅ pronto, 🚧 em andamento). Nunca em títulos nem no meio de frases.
- **Links relativos** para arquivos do próprio repositório (`[LICENSE](LICENSE)`), absolutos para fora.
- **Blocos de código** sempre com a linguagem indicada (` ```bash `, ` ```python `).
- **Atualize o README no mesmo commit** que muda o que ele descreve (comando, pasta, tamanho do executável).

## 2. Ordem das seções

| # | Seção | Obrigatória? |
|---|-------|--------------|
| 1 | Título, subtítulo e badges | sim |
| 2 | Aviso de projeto em equipe | se for de equipe |
| 3 | Resumo (2 ou 3 frases) | sim |
| 4 | Links principais (site, download) | se houver |
| 5 | Captura de tela | sim |
| 6 | Sobre / funcionalidades | sim |
| 7 | Detalhes específicos (como jogar, seções da página, decisões de design) | quando fizer sentido |
| 8 | Stack | sim |
| 9 | Requisitos | se precisar instalar algo |
| 10 | Como rodar localmente | sim |
| 11 | Build / deploy | se houver |
| 12 | Estrutura de pastas | sim |
| 13 | Status do desenvolvimento | opcional |
| 14 | Créditos | se usar trabalho de terceiros ou de equipe |
| 15 | Autor | sim |
| 16 | Licença | sim |

## 3. O que vai em cada seção

**Título e subtítulo.** Nome do projeto como `#`. Na linha de baixo, em negrito, uma frase do que é, seguida das tecnologias principais separadas por ` · `.

**Resumo.** Responde três perguntas: o que é, para quem é e o que tem de especial. Sem histórico, sem jargão.

**Links principais.** Um link por linha, com marcador (🔗, 📦). Coloque primeiro o que a maioria das pessoas quer: ver funcionando.

**Captura de tela.** `![Descrição do que aparece](docs/img/preview.png)`. O texto alternativo descreve a imagem. Largura de 1280 px para sites; tela real do programa para apps e jogos.

**Sobre / funcionalidades.** Lista do que o projeto faz, com dados concretos quando existirem (quantidade de fases, de inimigos, de telas).

**Detalhes específicos.** Seções próprias do tipo de projeto. Exemplos: "Como jogar" e "Controles" em jogos, "Seções da página" e "Decisões de design" em sites, "Endpoints" em APIs.

**Stack.** Lista curta com link oficial de cada tecnologia. Diga também o que o projeto *não* usa quando isso for relevante ("sem framework, sem build").

**Requisitos.** Versões mínimas que foram testadas.

**Como rodar localmente.** Passo a passo numerado ou bloco de comandos que funciona do zero (veja a seção 6).

**Build / deploy.** O comando exato usado, onde o resultado aparece e o que não deve ir para o Git.

**Estrutura de pastas.** Árvore em bloco de código com um comentário curto por item. Só o que importa: não liste cada arquivo.

**Status.** Lista com ✅ e 🚧. Só o que é verdade hoje.

**Créditos.** Equipe, autores de assets, fontes, músicas. Se a origem de um asset for incerta, diga isso com honestidade.

**Autor.** Nome, cargo curto, GitHub, LinkedIn e e-mail.

**Licença.** Uma linha. Se houver arquivo `LICENSE`, aponte para ele. Se não houver, diga as condições em uma frase.

## 4. Badges

Estilo sempre `flat-square`. No máximo 4 badges. Cor amarela `FBBF24` para o link principal.

```markdown
[![Site no ar](https://img.shields.io/badge/site-online-FBBF24?style=flat-square)](https://exemplo.vercel.app)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-3675B8?style=flat-square)](LICENSE)
```

Para outras tecnologias: `https://img.shields.io/badge/<Nome>-<cor hex>?style=flat-square&logo=<slug do simpleicons.org>&logoColor=white`.

## 5. Projetos em equipe e "minha atuação"

Em projeto de equipe, logo abaixo dos badges, um bloco de citação com três linhas:

```markdown
> **Projeto acadêmico desenvolvido em equipe (N pessoas), <resultado real, se houver>.**
> Minha atuação: <o que eu fiz, em 2 ou 3 itens>.
> Repositório original da equipe: [usuario/repo](https://github.com/usuario/repo)
```

- Escreva só o que você fez de fato. Na dúvida, confira o histórico de commits.
- Nunca diminua nem omita colegas: liste a equipe completa em "Créditos".
- Se o repositório for um fork, deixe o link do original visível.

## 6. Passos de execução e build que funcionam

- **Teste os comandos** em uma pasta limpa antes de publicar.
- Comece pelo `git clone` e pelo `cd` para a pasta certa.
- Mostre a instalação de dependências (`pip install ...`, `npm install`).
- Use comandos que funcionem no sistema do público principal. Se mudar entre sistemas (por exemplo `python` e `python3`), diga isso em uma linha.
- Diga o que deve acontecer no fim ("abre uma janela em tela cheia", "acesse `http://localhost:8000`").
- Para build, copie o comando exato usado no último build, com todas as opções.
- Diga quais pastas geradas ficam fora do Git (`build/`, `dist/`, `node_modules/`) e confira se estão no `.gitignore`.

## 7. Modelo para copiar

Troque tudo entre `<` e `>` e apague as seções que não se aplicam.

````markdown
# <Nome do projeto>

**<O que é, em uma frase>** · <Tecnologia> · <Tecnologia>

[![Site no ar](https://img.shields.io/badge/site-online-FBBF24?style=flat-square)](<url do site>)
[![<Tecnologia>](https://img.shields.io/badge/<Tecnologia>-<cor>?style=flat-square&logo=<slug>&logoColor=white)](<url oficial>)

> **Projeto acadêmico desenvolvido em equipe (<N> pessoas), <resultado>.**
> Minha atuação: <o que eu fiz>.
> Repositório original da equipe: [<usuario/repo>](<url>)

<Resumo em 2 ou 3 frases: o que é, para quem é, o que tem de especial.>

🔗 **Site no ar:** [<dominio>](<url>)
📦 **Download:** [<arquivo>](<url>)

![<Descrição da captura>](docs/img/preview.png)

## Sobre

- <Funcionalidade com dado concreto>
- <Funcionalidade com dado concreto>

## <Seção específica: Como jogar / Seções da página / Endpoints>

<Conteúdo.>

## Stack

- **[<Tecnologia>](<url>)**: <para que foi usada>

## Requisitos

- <Ferramenta> <versão mínima>

## Como rodar localmente

```bash
git clone https://github.com/joaobatis1a/<repo>.git
cd <repo>
<instalar dependências>
<rodar>
```

<O que deve acontecer.>

## Build / deploy

```bash
<comando exato>
```

<Onde fica o resultado e o que não vai para o Git.>

## Estrutura

```
<repo>/
├── <pasta>/     # <para que serve>
└── <arquivo>    # <para que serve>
```

## Status do desenvolvimento

- ✅ <Pronto>
- 🚧 <Em andamento>

## Créditos

- **<Nome>**: <o que fez>

## Autor

**João Batista Neto**
<Cargo curto>

- GitHub: [@joaobatis1a](https://github.com/joaobatis1a)
- LinkedIn: [joao-batista-silva-neto](https://linkedin.com/in/joao-batista-silva-neto)
- E-mail: [profissionalba1is1a@gmail.com](mailto:profissionalba1is1a@gmail.com)

## Licença

<Distribuído sob a licença MIT. Veja [LICENSE](LICENSE).>
````

## 8. Checklist final

- [ ] Título, subtítulo e no máximo 4 badges `flat-square`
- [ ] Resumo responde: o que é, para quem é, o que tem de especial
- [ ] Links principais funcionando
- [ ] `docs/img/preview.png` existe e mostra a versão atual
- [ ] Todo número e todo fato foi conferido no código ou no histórico
- [ ] Projeto em equipe tem o bloco "minha atuação" e a equipe completa em Créditos
- [ ] Comandos de execução e build testados do zero
- [ ] Pastas geradas estão no `.gitignore`
- [ ] Estrutura de pastas bate com o repositório
- [ ] Nenhum travessão (—) no texto
- [ ] Nenhum e-mail além de `profissionalba1is1a@gmail.com`
- [ ] Emojis só como marcadores, no máximo um por linha
- [ ] Autor como "João Batista Neto"
- [ ] Linha de licença presente
