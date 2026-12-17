# README de perfil do GitHub

O modelo está em `modelos/readme/README.md`, o print em `exemplos/readme-perfil.png` e o gerador das imagens em `modelos/scripts/gerar-svgs.mjs` (com `texto-svg.mjs`).

## Ideia central

O README é a vitrine. Cada elemento leva ao portfólio, e o visual é o mesmo do site (fontes e cores iguais).

O GitHub não deixa usar fontes nem CSS no README. Por isso, todo texto "bonito" é um **SVG com o texto convertido em `<path>`**, gerado com opentype.js e as fontes do pacote @fontsource (arquivos woff). Assim a fonte aparece igual em qualquer computador.

```bash
npm i -D opentype.js @fontsource/bricolage-grotesque @fontsource/instrument-sans @fontsource/jetbrains-mono
node scripts/gerar-svgs.mjs ../<usuario>/assets   # gera banner, botões, títulos, rótulos, cartões e agora.svg
```

## Estrutura (de cima para baixo, tudo centralizado em `<div align="center">`)

1. **Banner** (`banner.svg`, 840x250):
   - à esquerda: "Olá, eu sou o", o nome grande, o cargo na cor de destaque e os detalhes ("Estagiário no BNE • ADS na UTP • Curitiba");
   - à direita: um trecho de código na linguagem principal (`var miguel = new Dev() { Stack = ".NET", ... }`);
   - **sem foto**, porque o avatar já aparece ao lado e a foto repetida fica estranha.
2. `<br>` e os **botões** (`botoes/*.svg`, altura 46): "Ver meu portfólio" preenchido na cor de destaque, depois LinkedIn, Currículo e E-mail com contorno. Nunca use link azul solto.
3. **Título de seção** (`titulos/*.svg`, 840x46): quadradinho de destaque, título e uma linha até o fim. Ponha um `<br>` antes, não dois, senão sobra espaço.
4. **Stack:**
   - para cada categoria: rótulo em pílula (`rotulos/*.svg`), depois os ícones 52x52;
   - **cada ícone é um link** para `https://<usuario>.github.io/stack/<slug>/`;
   - ícones do skillicons.dev (`?i=cs&theme=dark`) ou Devicon em quadrado (`assets/stack/*.svg`);
   - termine com `<sub>Clique num ícone para ver como eu uso cada tecnologia.</sub>`;
   - não ponha texto em cima de cada ícone.
5. **Projetos:**
   - 2 cartões lado a lado (`width="49%"`), `projetos/<slug>.svg` com 412x206;
   - cada cartão tem logo (PNG em base64 recortado com `clipPath rx=14`), tipo, nome, 2 linhas de descrição e 3 bolinhas de tecnologia;
   - **o link do cartão vai para a página do projeto no portfólio**, nunca para um repositório demonstrativo ou "fake". O portfólio mostra o link do repositório e do app.
6. **Contribuições:** `https://<usuario>.github.io/contribuicoes.svg?v=N`, com link para `/contribuicoes/`. A imagem é gerada de novo todos os dias pelo deploy (veja `contribuicoes-ao-vivo.md`).
7. **Agora** (`agora.svg`): um cartão no formato de resposta de API, `GET /<nome>/agora 200 OK` e um JSON com trabalhando, construindo, estudando e foco.

## Regras

- **Toda imagem do README é um link para o portfólio, sem exceção.**
  - O GitHub transforma em link qualquer imagem solta, e ela abre o próprio arquivo SVG numa página sem sentido. Envolva **cada** `<img>` em `<a href="...">`.
  - Destinos:

    | Imagem | Destino |
    |---|---|
    | Banner | Home do portfólio |
    | Título "Stack" | `/stack/` |
    | Rótulo de categoria | `/stack/#<categoria>` (a página de stack precisa ter `id` em cada categoria, ex. `ancoraCategoria()` no modelo) |
    | Ícone | `/stack/<slug>/` |
    | Título "Projetos" | `/projetos/` |
    | Cartão de projeto | `/projetos/<slug>/` |
    | Título "Contribuições" e calendário | `/contribuicoes/` |
    | Título e cartão "Agora" | Home |
    | Botão "Currículo" | O PDF publicado no portfólio |

  - As únicas exceções são os botões LinkedIn e E-mail.
  - **Para conferir**, baixe o HTML do perfil e confira que o número de `<img>` é igual ao número de `<a href><img>`, e que todo `href` começa com a URL do portfólio (exceto LinkedIn e `mailto:`):
    ```powershell
    $h=(Invoke-WebRequest "https://github.com/<u>" -UseBasicParsing).Content
    $i=$h.IndexOf('markdown-body'); $art=$h.Substring($i,$h.IndexOf('</article>',$i)-$i)
    [regex]::Matches($art,'<img').Count; [regex]::Matches($art,'<a[^>]*href="([^"]+)"[^>]*>\s*<img') | % { $_.Groups[1].Value } | Group
    ```
    Depois faça um `HEAD` em cada destino e confira que todos dão 200.
- **URLs das imagens:**
  - imagens fixas: `raw.githubusercontent.com/<u>/<u>/main/assets/...?v=N`;
  - a imagem que muda todo dia: GitHub Pages (expira em 10 minutos).
  - **Aumente o `?v=N` toda vez que trocar uma imagem**, por causa do cache do GitHub (camo).
- **Ícones só com `width`, nunca `width` e `height` juntos.** Com os dois, o GitHub coloca um fundo cinza de reserva (`background-color: var(--bgColor-muted)`) atrás da imagem, e um ícone transparente fica com fundo cinza. Ícone quadrado com `width="52"` já fica 52x52, com a mesma área clicável.
- **Ícones locais** (`assets/stack/*.svg`), iguais aos do portfólio, em vez de skillicons.dev. Tire o quadrado cinza (`#242938`) dos ícones sem cor própria e deixe o fundo transparente. Logos que têm fundo próprio (C#, .NET, TypeScript, Git, Rider, EF Core) ficam como são.
- **`alt` descritivo** em toda imagem: o texto do README está "preso" dentro dos SVGs, então o `alt` é o que leitores de tela e buscadores leem.
- **Nada de** contador de visitas, troféus, GIFs ou estatísticas genéricas (github-readme-stats).
- Esconda os repositórios fracos (tornar privado). **Peça confirmação de cada um.**
- Peça ao usuário para fixar 2 a 4 repositórios ("Customize your pins"; não existe API para isso). O projeto principal vem primeiro.
- O repositório de perfil (`<u>/<u>`) precisa ser público.

## Variações

`readme-variacoes.md` tem estruturas alternativas para outros perfis (front-end, dados, júnior sem experiência). Use quando o usuário pedir algo mais simples, ou só em Markdown.
