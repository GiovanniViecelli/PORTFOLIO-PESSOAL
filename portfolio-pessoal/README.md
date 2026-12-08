# Relatório Técnico: Portfólio Pessoal

**Estudante:** Giovanni Viecelli
**Curso:** Desenvolvimento de Sistemas
**Unidade Curricular:** LIMA e CSS – Estilização e Interfaces Web (Projeto Integrador, MSEP)

## 1. Objetivo e público

O portfólio apresenta meus projetos, habilidades e interesses de forma clara e profissional. O público principal são recrutadores e empresas da área de tecnologia, além de colegas e professores.

## 2. Tecnologias utilizadas

HTML5 (estrutura semântica com header, nav, main, section e footer), CSS3 (toda a estilização) e uma linha de JavaScript (`window.print()`) para o botão de impressão.

## 3. Recursos aplicados e onde foram usados

| Recurso | Onde foi usado (css/style.css) |
|---|---|
| Seletores (elemento, classe, ID, agrupado, avançado) | `body`, `.card`, `#inicio`, `h1, h2, h3`, `a[target="_blank"]::after`, `.habilidade:nth-child(even)`, `.tags > li`, `::first-letter` |
| Cores (hex, RGB, RGBA, currentColor) | Variáveis em `:root` (hex, `rgb()` e `rgba()`); `currentColor` nas tags e no botão de contorno |
| Gradientes (`linear-gradient`) | Hero (`#inicio`), botões (`.botao`) e rodapé (`.rodape`) |
| CSS Columns | `.sobre-colunas` com `column-count: 2` e `column-gap: 3rem` |
| Transformações 2D | `rotate()` no terminal e nas habilidades, `translate()` nos cards e botões, `scale()` nos botões, cards e imagens |
| Transition | Links do menu, botões, cards de projetos, habilidades e cards de interesses |
| Animation | `@keyframes aparecer` (texto do hero) e `@keyframes flutuar` (terminal) |
| Border Image | `.interesse` (cards de interesses) e `.botao-imprimir` |
| Múltiplos backgrounds | Hero com grade (imagem), brilho radial, gradiente linear e cor de fundo |
| Fontes personalizadas | `@font-face` com Inter Regular e Bold locais, na pasta `fonts/` |
| Estilo para impressão | `@page` (A4, margem de 2 cm) e `@media print`; botão "Imprimir / PDF" com `window.print()` |

## 4. Links

- GitHub: https://github.com/GiovanniViecelli
- Projeto Gisburguer: https://github.com/GiovanniViecelli/hamburgueria-gisburguer

## 5. Justificativas das escolhas visuais

- **Tema escuro e minimalista:** destaca o conteúdo e transmite uma imagem moderna e profissional, comum na área de tecnologia.
- **Azul como cor principal:** passa confiança e combina bem com fundos escuros. O contraste entre texto claro e fundo escuro garante boa leitura.
- **Fonte Inter:** é limpa e legível, e funciona bem em telas e na impressão.
- **Terminal decorativo no hero:** reforça a identidade de desenvolvedor sem poluir o layout.
- **Animações suaves:** as transições e os efeitos de hover dão resposta ao usuário sem distrair. Quem prefere menos movimento tem a opção `prefers-reduced-motion`.
- **Responsividade:** o layout usa grid e media queries, então se adapta a celular, tablet e computador. A versão impressa remove menu, botões e fundos e usa texto preto sobre branco.
