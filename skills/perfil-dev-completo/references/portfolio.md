# Portfólio

O modelo completo, em produção, está em `modelos/portfolio/`; os prints estão em `exemplos/portfolio-*.png`.

## Arquitetura

- **Stack:** Next.js (App Router) + React + TypeScript + Tailwind v4.
- **Export estático:** `output: "export"`, `trailingSlash: true` e `images.unoptimized: true` no `next.config.ts`.
- **Hospedagem:** GitHub Pages, no repositório `<usuario>.github.io`. O deploy é feito por Actions, com o modelo `modelos/scripts/deploy.yml`. Em Settings > Pages, escolha "GitHub Actions" como fonte.
- **Dados separados das telas**, em `src/data/`:
  - `perfil.ts`: nome, cargo, cidade, links, resumo, experiência e as "rotas" do bloco de API do topo;
  - `projetos.ts`: o tipo `Projeto`, com os campos abaixo;
  - `stack.ts`: cada tecnologia com slug, nome, categoria, ícone e textos de "como eu uso";
  - `en.ts`: tradução natural em inglês de `perfil`, `experiencia`, `rotasApi`, `categorias`, `projetos` e `stack`, usada pelo seletor `PT | EN` sem mexer nos arquivos base;
  - `contribuicoes.json` e `github.json`: gerados por script (veja `contribuicoes-ao-vivo.md`).
- **Campos de `Projeto`:** `slug`, `nome`, `logo`, `visibilidade` ("Público" | "Privado" | "Interno"), `tipo`, `periodo`, `resumo`, `problema`, `solucao[]`, `areas?[]` (entregas de estágio em grupos), `destaquesTecnicos[]`, `stack[]`, `links[]`, `observacao` e `contribuicoes`.
- **Páginas** (todas com `generateStaticParams`):
  - `/`: hero, "o que eu faço", projetos, stack e contribuições;
  - `/projetos/` e `/projetos/[slug]/`: título com logo, ficha (Tipo / Período / Código), problema, o que construí, decisões técnicas e, na lateral, "Feito com" e "Minhas contribuições";
  - `/stack/` e `/stack/[slug]/`: "Onde eu usei" (projetos) e "Também em …";
  - `/contribuicoes/`: calendário ao vivo, barras por mês e lista por projeto.
- **Componentes:**
  - `Idioma`: contexto cliente com `useSyncExternalStore` (padrão `"pt"` no build estático, sem erro de hidratação nem `setState` em `useEffect`), salva no `localStorage`, aceita `?lang=en` / `?lang=pt` na URL e atualiza `document.documentElement.lang`;
  - `LinhaProjeto`: linha larga e clicável com logo, nome, resumo e até 6 ícones;
  - `IconeTec`;
  - `Resposta`: abas de "rotas de API" falsas que mostram JSON colorido. É o elemento de assinatura para dev back-end;
  - `Calendario`;
  - `ContribuicoesAoVivo`;
  - `Barras`;
  - `Cabecalho` (com seletor discreto `PT | EN` que troca o botão Currículo/Resume para o PDF no idioma escolhido; o nome no topo volta para `/` nas páginas internas e leva ao GitHub quando já está na home) e `Rodape`.
- **Idioma (PT padrão + EN opcional):**
  - Português é o padrão no HTML estático; páginas que exportam `metadata` ou `generateStaticParams` ficam como Server Components e delegam a renderização traduzida para um `Conteudo.tsx` cliente na mesma pasta.
  - Mantenha os `id` das seções de `/stack/` (`#back-end`, `#banco-de-dados`, `#front-end`, `#ferramentas`) sempre nos slugs originais, para não quebrar os links do README do GitHub quando o site estiver em inglês.

## Design (o que o usuário aprovou e o que rejeitou)

- **Rejeitado: imitar o GitHub.** O usuário achou estranho ("parece que eu tô e não tô"). O site tem que ter identidade própria.
- **Aprovado: tema escuro com uma cor forte.** Os tokens de `globals.css` do modelo são:
  - fundos: papel `#100c0d`, cartão `#181213`, papel-2 `#221617`;
  - textos: tinta `#f6eeee`, suave `#bba7a8`;
  - linhas: `#302223`;
  - destaque: vermelho `#ff6b70`, botão `#d7263d`.

  Para outro usuário, escolha outra cor de destaque, pensando no mundo dele, com a skill `frontend-design`. Não copie o vermelho.
- **Fontes:** Bricolage Grotesque (títulos, bold, `letter-spacing -0.035em`, `line-height .95`), Instrument Sans (texto) e JetBrains Mono (código). Carregue com `next/font/google`.
- **Ícones de stack: logo real, nunca monograma inventado.**
  - Use skillicons.dev (tema escuro), baixados para `public/icones/`.
  - Se o skillicons não tiver o ícone, use o Devicon (MIT) dentro de um quadrado no mesmo estilo: `svg 256x256`, `rect rx=60 fill=#242938`, logo em `x=26 y=26 width=204`.
  - Quando duas tecnologias têm o mesmo logo oficial (React e React Native usam o mesmo átomo), mantenha o logo e mude a moldura: o React Native fica com o átomo dentro de um celular.
  - Confira cada logo olhando a imagem: "ASP.NET Core", "EF Core", "SQL Server", "React Native", "Azure DevOps" e "Claude Code" já vieram errados.
- **Logos dos projetos:** tire do repositório (`public/icone-512.png`, `assets/logo*.png`, `*.svg`). Escolha a versão que funciona em fundo escuro.
  - Aparece em todo lugar onde o nome do projeto é título: lista, página do projeto, "Onde eu usei" e cartões do README.
  - Projeto sem logo ganha um monograma no estilo do site, que também vira o `icon.svg` da aba.
- **Foto:** fica só no hero do site e no avatar do GitHub e do LinkedIn. Nunca repita a mesma foto no banner do README.
- **Movimento:** pouco. Respeite `prefers-reduced-motion`.

## Textos

- **Hero, teste dos 10 segundos:** quem é, o que faz, qual stack e onde clicar.
- **Cada projeto:** problema, o que eu construí e decisões técnicas, com números verificados.
- **Estágio:** separe em 4 a 6 áreas, com 3 ou mais itens cada. "Só 3 entregas" parece pouco. Mostre o volume real.
- **Nenhum número fixo que envelhece** ("114 commits") no meio do texto. Números vivem no quadro de contribuições, que se atualiza.

## Verificação

1. Rode `npm run lint` e `npm run build`: todas as páginas estáticas têm que ser geradas.
2. Abra o preview em 1366px e em 375px. Confira que `document.documentElement.scrollWidth > innerWidth` dá `false` e que o console não mostra erros.
3. Depois do deploy, rode `gh run list -L 1` (tem que dar success) e abra a URL publicada.
