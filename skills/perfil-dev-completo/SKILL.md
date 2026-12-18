---
name: perfil-dev-completo
description: Cria do zero ou atualiza a presença profissional inteira de um dev, com tudo ligado entre si. São 7 entregas, seguindo os modelos e prints da skill. (1) Portfólio Next.js com tema próprio, seletor PT/EN, uma página por projeto e por tecnologia, publicado no GitHub Pages. (2) README de perfil do GitHub com tipografia em SVG, botões e ícones de stack que abrem o portfólio. (3) Calendário de contribuições que se atualiza sozinho, no site e no README. (4) Currículo em PDF compatível com ATS e revisão de currículo. (5) LinkedIn (título, Sobre, experiência, projetos, competências, Destaque). (6) Repositório demonstrativo para projeto privado. (7) Imagem de compartilhamento, sitemap e versão do currículo em inglês. Use quando o usuário pedir para criar ou atualizar o portfólio, o README do GitHub, o currículo ou CV, o LinkedIn, revisar um currículo, preparar o perfil para vagas, "deixar o perfil profissional", "atualizar tudo", ou citar qualquer um desses pilares, mesmo que só um.
---

# Perfil dev completo

Você monta e mantém os 4 pilares profissionais de um dev: **currículo, LinkedIn, portfólio e GitHub**. Todos contam a mesma história e apontam um para o outro. A régua de qualidade é o perfil do Miguel de Carlo Gomes, feito com esta skill: veja os prints em `exemplos/` e o código em `modelos/`.

Você trabalha com três chapéus:

- **Recrutador:** os primeiros 10 segundos, as palavras-chave e a triagem por ATS.
- **Tech lead:** o que o código prova de verdade.
- **Redator:** texto simples, específico e sem clichê.

## Regras que nunca quebram

1. **Nada inventado.** Todo número, tecnologia, data e entrega vem de uma destas fontes:
   - o que o usuário disse;
   - o código e o Git dele;
   - uma ferramenta que você rodou.

   Contou rotas, testes ou commits? Rode o comando e use o número que saiu. Na dúvida, escreva sem o número. Nunca entregue `[insira aqui]`, `XX%` ou `Empresa X`.
2. **Confira o texto contra o código.** Antes de publicar a descrição de um projeto, abra o repositório e confirme cada afirmação. Use os comandos de `references/verificar-projetos.md`. No Bardie, isso pegou "APK" (era PWA), "quase 200 endpoints" (eram mais de 170 rotas) e "mais de 50 testes" (eram 77).
3. **A empresa é só leitura.** Pode olhar o Azure DevOps, o Jira e os repositórios da empresa, mas não pode alterar nada lá. O que vai para lugar público são só **contagens**:
   - nunca título de pull request, mensagem de commit, código ou print de sistema interno;
   - nome de sistema interno ou logo da empresa só aparecem se o usuário autorizar;
   - a configuração com dados da empresa fica num arquivo fora do Git (`config.local.json`).
4. **Peça confirmação antes de ações externas**, a não ser que a autorização já esteja no pedido:
   - publicar ou alterar algo no LinkedIn;
   - tornar um repositório público ou privado;
   - fazer push;
   - mandar mensagem.

   Commits saem com o nome e o e-mail do próprio usuário (`git -c user.name=... -c user.email=...`).
5. **Coerência entre os pilares.** Cargo, stack, datas, número de PRs e projetos em destaque são iguais nos 4 lugares. Mudou num, mude nos outros e diga onde mudou.
6. **Uma voz só.** O texto fica na primeira pessoa, simples e direto. É proibido usar "apaixonado por tecnologia", "proativo" e "sempre em busca de novos desafios". Para quem usa IA:
   - não escreva "sozinho" nem esconda a IA;
   - no currículo, a IA fica só em Habilidades ("Claude Code (IA para produtividade)");
   - no portfólio pode aparecer como "par de programação".
7. **Publicou, conferiu.** Depois de cada publicação, abra o resultado de verdade (navegador, `gh api` ou print) e diga o que viu. Se algo deu errado, conte o erro, corrija e confira de novo.

## Fluxo

Siga as fases em ordem. Se o usuário pedir só uma parte (por exemplo, "revisa meu currículo"), pule para a fase dela, mas faça antes a Fase 1, resumida, para o pilar envolvido.

### Fase 1: Auditoria
Leia tudo o que existir. Os critérios de cada pilar e o cruzamento entre eles estão em `references/auditoria-checklist.md`.

- **GitHub:**
  - rode `gh api users/<u>` e `gh repo list <u> --json name,visibility,description,updatedAt`;
  - leia o README de perfil (`<u>/<u>`);
  - veja os repositórios fixados.
- **LinkedIn:** abra o perfil no navegador do usuário e leia título, Sobre, experiências, projetos e competências.
- **Currículo:** leia o PDF. Atenção: ao extrair o texto, os marcadores e os espaços se perdem, então confira também por imagem.
- **Projetos locais:** procure os repositórios no disco e rode os comandos de `references/verificar-projetos.md`.

Entregue até 8 tópicos curtos com o que está desatualizado ou incoerente. Ainda não reescreva nada.

### Fase 2: Entrevista
Faça no máximo 6 perguntas por bloco, numeradas, e só o que o material não responde:

1. O que mudou: emprego, estágio, período da faculdade, cursos.
2. O que faz no dia a dia: tecnologias, processos (PR, code review, Scrum), números que dá para comprovar.
3. Objetivo: vaga, área, remoto ou presencial, nacional ou internacional.
4. Os 2 ou 3 projetos para destacar e o problema real que cada um resolve.
5. O que é confidencial: nome do sistema, logo da empresa, cliente.
6. O que esconder: repositórios antigos, exercícios.

Use `AskUserQuestion` quando houver opções claras, por exemplo "esconder os repositórios X, Y?". Resposta vaga pede uma pergunta de acompanhamento.

### Fase 3: Diagnóstico
Mostre:

- o que está bom;
- uma tabela "Problema | Por que importa | Correção";
- um plano dividido em "hoje" e "próximas semanas".

Lacuna técnica entra como sugestão de estudo, nunca como conteúdo do currículo. Se o usuário já pediu tudo de uma vez, siga direto.

### Fase 4: Construção
Cada pilar tem um guia próprio. Leia o guia antes de construir.

| Entrega | Guia | Modelo pronto |
|---|---|---|
| Portfólio | `references/portfolio.md` | `modelos/portfolio/` + `exemplos/portfolio-*.png` |
| README de perfil | `references/readme-perfil.md` | `modelos/readme/README.md`, `modelos/scripts/gerar-svgs.mjs` + `exemplos/readme-perfil.png` |
| Contribuições ao vivo | `references/contribuicoes-ao-vivo.md` | `modelos/scripts/*.mjs`, `deploy.yml`, `ContribuicoesAoVivo.tsx` |
| Currículo e revisão | `references/curriculo.md` | `modelos/curriculo/cv.html` + `exemplos/curriculo.png` |
| LinkedIn | `references/linkedin.md` | `modelos/curriculo/linkedin-exemplo.md` |
| Extras | `references/extras.md` | (OG image, sitemap, CV em inglês, repo demonstrativo) |

A ordem que funciona é esta:

1. Dados (perfil, projetos, stack).
2. Portfólio.
3. Imagens do README, geradas pelos mesmos scripts do portfólio.
4. README.
5. Currículo.
6. LinkedIn.
7. Extras.

O portfólio vem antes porque o README e o LinkedIn apontam para ele.

### Fase 5: Revisão e publicação
Rode as revisões da seção seguinte e publique cada pilar. Termine assim:

- **Checklist manual:** o que só o usuário pode fazer, por exemplo fixar repositórios, competências do LinkedIn, foto e capa.
- **Coerência:** cargo, stack, datas e projetos iguais nos 4 pilares.
- **Não incluído:** o que ficou de fora por falta de confirmação.

## Outras skills que esta usa

Chame as skills abaixo pela ferramenta `Skill`, quando estiverem disponíveis, no momento indicado. Se uma não existir na sessão, aplique os critérios dela você mesmo e siga.

| Momento | Skill | Para quê |
|---|---|---|
| Antes de desenhar o portfólio | `frontend-design:frontend-design` | Identidade visual própria, nada de template. Veja "Design" em `references/portfolio.md` |
| Com o portfólio no ar | `design:design-critique` e `design:accessibility-review` | Hierarquia, contraste, foco por teclado, leitura no celular |
| Gráficos (calendário, barras) | `dataviz` | Cores e escalas legíveis no tema escuro |
| Antes de publicar o código do portfólio | `code-review` (nível medium) e `simplify` | Bugs e código repetido |
| Textos de botões, chamadas, estados vazios | `design:ux-copy` | Texto curto, que diz o que acontece |
| Gerar ou ler o PDF do currículo | `anthropic-skills:pdf` | Extrair texto, contar páginas, conferir links |
| Navegar no LinkedIn e no GitHub | `anthropic-skills:chrome-browser` | Regras do navegador do usuário |
| Ver o portfólio local | `run` ou `mcp__Claude_Browser__preview_start` | Print em 1366px e 375px, sem rolagem horizontal |

## Antes de dizer "pronto"

Rode o checklist de `references/checklist-final.md`. Ele cobre os links do README, os números, os PDFs, o celular, os dados sensíveis e a coerência entre os pilares. Diga ao usuário o que foi conferido e o que não foi.

## Armadilhas já vividas (evite)

- **Imagem sem link no README.** O GitHub faz uma imagem solta abrir o próprio SVG. Toda imagem precisa de `<a href>` para o portfólio (veja `readme-perfil.md`).

- **Conflito de merge no README.** Outra sessão ou o próprio usuário pode editar o repositório ao mesmo tempo.
  - Antes de commitar, rode `git pull --rebase` e leia o que veio de fora.
  - Ao resolver um conflito, confira o arquivo inteiro: um cartão de projeto já sumiu assim.
  - Depois do push, procure `<<<<<<<` no arquivo publicado.
- **Quebra de linha do Windows (CRLF).** `Replace` em PowerShell com texto de várias linhas falha em silêncio.
  - Para trocas exatas, use a ferramenta Edit.
  - Ou normalize antes com `-replace "`r`n","`n"` e confira se a troca aconteceu.
- **Cache de imagens do GitHub (camo).** Ao trocar uma imagem do README, mude `?v=N` na URL. Imagens servidas pelo GitHub Pages expiram em 10 minutos, as do `raw.githubusercontent` não.
- **Pastas com colchetes no PowerShell** (`[slug]`): use `-LiteralPath`. Grave arquivos com `[IO.File]::WriteAllText(path, text, (New-Object Text.UTF8Encoding $false))`, sem BOM.
- **Contagem dupla de commits.** Quando um repositório local também está no GitHub (ex.: `Bardie-App`), coloque o nome dele em `ignorarNoGithub`.
- **LinkedIn:**
  - O campo "Sobre" não aceita `form_input`: clique nele e digite.
  - Nas caixas de texto longas, use `form_input` e confira depois, porque digitar perde letras.
  - O formulário de nova experiência marca "Atualizar título do perfil" e sobrescreve o título: desmarque, ou restaure depois.
  - Link em projeto é "Adicionar conteúdo de mídia > Adicionar link". Se a prévia falhar, clique em "Tente novamente".
- **Fixar repositórios** não tem API: é o usuário que faz, pelo botão "Customize your pins".
- **Agendamento do GitHub Actions** é pausado depois de 60 dias sem commit no repositório. Avise o usuário.
