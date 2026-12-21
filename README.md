# Landing Page Arquitetura — InDecor

Landing page **educacional** para simular a divulgação de um evento de design de interiores. O projeto apresenta a proposta do evento, benefícios, local ilustrativo e um formulário de inscrição **sem envio de dados**.

> **Atenção:** o evento, a data, o endereço e as inscrições são fictícios. Este site não representa um evento real nem recebe inscrições. Não informe dados pessoais reais no formulário.

**[Ver a demonstração no GitHub Pages](https://jkdev31.github.io/landing-page-arquitetura/)**

## Prévia da página

![Captura real da versão desktop da Landing Page Arquitetura InDecor, com apresentação do evento fictício, formulário demonstrativo e seções de ambientes](img/preview-desktop-arquitetura.webp)

*Captura completa da demonstração publicada. Projeto educacional: o evento é fictício e não recebe inscrições reais.*

## O que a página apresenta

- Seção de abertura com data ilustrativa e apresentação do evento fictício.
- Formulário visual de inscrição com campos de nome, e-mail, telefone e interesse. Os campos podem receber texto, mas não existe envio, backend ou armazenamento de inscrições pelo projeto.
- Seções de benefícios, localização, detalhes de decoração e chamada para visualizar o formulário.
- Layout com estilos adaptados a diferentes larguras por media queries.

## Tecnologias utilizadas

- **HTML5** — estrutura e conteúdo.
- **CSS3** — estilização e regras de responsividade em arquivos separados.
- **WebP** — imagens em formato WebP com `srcset`/`sizes` para carregamento responsivo (Fase 4).
- **Google Fonts** — tipografia carregada externamente.
- **Bootstrap Icons** — ícone de localização carregado por CDN.

Não há JavaScript nem sistema de inscrição implementado neste repositório.

## Organização

- `index.html` — conteúdo e formulário demonstrativo.
- `css/style.css` — estilos principais.
- `css/media-query.css` — estilos para diferentes larguras de tela (breakpoints 768px e 992px).
- `img/` — imagens utilizadas no layout (WebP responsivo).
- `img/preview-social.jpg` — capa de compartilhamento com o logotipo oficial JkDeV, identificação da Landing Page Arquitetura — InDecor e indicação de projeto educacional. Contém uma composição ilustrativa de interiores, não uma captura literal da interface.
- `favicon.svg` — ícone vetorial da aba do navegador (cor primária do projeto).
- `robots.txt` — instruções para rastreadores de busca.
- `sitemap.xml` — mapa do site para indexação.

A página inclui metadados **Open Graph** e **Twitter Card** para apresentar título, descrição e imagem quando o link for compartilhado. A atualização das prévias em plataformas externas pode depender do cache de cada rede.

## Refatoração e melhorias (Fases 1–5)

O projeto foi desenvolvido inicialmente como exercício educacional em cursos. A seguir, as melhorias aplicadas para deixá-lo com cara profissional:

- **Fase 1 — Estrutura e semântica:** skip link para navegação por teclado, `<main>` com `tabindex="-1"`, headings hierárquicos (H1/H2/H3), ícones com `aria-hidden`, formulário com `aria-label`/`aria-describedby`, indicação de foco visível (`:focus-visible`).
- **Fase 2 — Correções de conteúdo:** acentuação e caracteres especiais corrigidos (UTF-8), textos revisados.
- **Fase 3 — CSS e responsividade:** tokens CSS (`--primary-strong`, `--secondary-strong`, `--focus-ring`, `--font-base`, `--radius`), reset `box-sizing`, grid responsivo na seção de benefícios, tipografia fluida com `clamp()`, parágrafo de localização tornado visível, remoção de seletor morto (`#footer span`) e `box-sizing` redundante, consolidação dos breakpoints em `media-query.css`.
- **Fase 4 — Imagens WebP responsivas:** 9 JPEGs substituídos por 14 WebP com `srcset`/`sizes` (800w/1200w/1920w) e `loading="lazy"`; `width`/`height` nos `` para evitar layout shift; `.detail img { height: auto }` para corrigir esticamento; `hrz-2.jpg` removida (não referenciada). Peso transferido medido em produção: **378 KB (mobile) / 503 KB (tablet) / 585 KB (desktop)**, contra ~2017 KB antes (~−71% a −81%).
- **Fase 5 — SEO:** `favicon.svg`, `link rel="canonical"`, `robots.txt` e `sitemap.xml`; metadados Open Graph e Twitter Card mantidos.

## Decisões técnicas

- As 3 imagens de detalhes (`#detail-1/2/3`) são decorativas e mantêm `alt=""`. **Pendente:** o proprietário pode fornecer descrições textuais para substituir por `alt` descritivo.
- O formulário é demonstrativo: botão de envio desabilitado, sem backend, sem armazenamento.
- O evento, data e endereço são fictícios; isso está sinalizado em avisos na página.

## Como executar localmente

1. Clone: `git clone https://github.com/JkDeV31/landing-page-arquitetura.git`
2. Abra a pasta do projeto.
3. Abra `index.html` em um navegador.

A tipografia e os ícones externos exigem conexão com a internet.

## Limitações e observações

- O formulário é um componente de demonstração, identificado por aviso e com botão de envio desabilitado.
- Os rótulos dos campos estão associados aos respectivos controles, e há indicação visual de foco para navegação por teclado.
- O botão da seção final é um link interno que leva ao formulário demonstrativo.
- A seção de benefícios apresenta temas ilustrativos de organização de ambientes, cores e materiais, móveis, iluminação e decoração. São exemplos editoriais de um evento fictício, não conteúdos de um evento real.
- Ainda não foi realizada auditoria completa de acessibilidade (WCAG), desempenho ou testes visuais em todos os dispositivos.
- As imagens de detalhes usam `alt=""` (decorativas); descrições textuais estão pendentes do proprietário.

## Licença

MIT License © 2024 Cleverson Lemes. Veja o arquivo [LICENSE](LICENSE) para os termos completos.

## Autor

Projeto educacional mantido por [JkDeV](https://github.com/JkDeV31).
