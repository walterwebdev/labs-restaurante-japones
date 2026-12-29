# Shari · restaurante japonês (labs)

> [!IMPORTANT]
> **Este é um modelo de teste (labs).** O Shari não existe: nome, endereço, telefone, preços, horários e depoimentos são fictícios, e as fotos são ilustrativas. O projeto serve para estudar e experimentar animações e interações na web, não é o site de um restaurante real.

**Ver no ar:** https://walterwebdev.github.io/labs-restaurante-japones/

Landing page com cara de cartaz japonês retrô: cores chapadas que trocam a cada seção, títulos pesados com sombra dura e fotos de comida recortadas por cima.

![Topo da página: o nome SHARI gigante com a barca de sushi na frente](arquivos/conceito/01-hero-desktop.jpg)

## O que tem na página

| Seção | Efeito |
|---|---|
| Abertura | Um nigiri em SVG se monta em quatro passos e a tela sobe em onda |
| Hero | A barca cai sobre o nome, pétalas em três camadas, parallax e hashis que dá para arrastar |
| Faixas | Dois letreiros cruzados correndo em sentidos opostos |
| O dia no Shari | Seção presa que conta o dia em quatro horários, trocando cor e fotos |
| Panorama | A foto do salão corre de lado com a rolagem |
| Cardápio | Os cards dos pratos atravessam na frente da palavra "SUSHI" |
| Mural | Polaroids que caem e podem ser arrastadas com o mouse |
| Fecho | A comanda sai "impressa" e o nome gigante sobe pelo rodapé |

A página se adapta ao celular e respeita a preferência de movimento reduzido do sistema.

## Tecnologias

- HTML, CSS e JavaScript puros, com [Vite](https://vite.dev/)
- [GSAP](https://gsap.com/) e ScrollTrigger nas animações
- [Lenis](https://github.com/darkroomengineering/lenis) na rolagem suave
- Fontes Dela Gothic One e Zen Kaku Gothic New, pelo [Fontsource](https://fontsource.org/)

## Como rodar

Precisa do [Node.js](https://nodejs.org/) (versão LTS).

```bash
npm install
```

```bash
npm run dev
```

Abra `http://localhost:5193/`.

Para gerar a versão final, na pasta `dist/`:

```bash
npm run build
```

A cada push na `main`, o GitHub Actions gera essa versão e publica no GitHub Pages (`.github/workflows/pages.yml`).

### Atalhos para testar

- `?pronto`: pula a abertura
- `?tema=matcha` ou `?tema=rosa`: troca a paleta inteira

## Estrutura

```
index.html       a página e a ordem das seções
src/sections/    o HTML e o CSS de cada seção
src/motion/      as animações, um módulo por seção
src/styles/      cores, fontes e estilos de base
public/          imagens e fontes
arquivos/        material original de referência (não entra no site)
```

Para mudar o site, edite `src/` e `public/`. A pasta `arquivos/` guarda a versão original, sem as correções feitas depois. O [CLAUDE.md](CLAUDE.md) explica a arquitetura e como personalizar.
