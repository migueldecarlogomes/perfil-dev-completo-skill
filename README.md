# perfil-dev-completo

Skill para agentes de IA (Claude Code, GitHub Copilot, Cursor, Codex e outros) que monta, do zero ou atualizando o que já existe, a presença profissional inteira de um dev. Tudo fica ligado entre si:

- **Portfólio** em Next.js com tema próprio, seletor **PT / EN** (incluindo troca automática do PDF do currículo), uma página por projeto e por tecnologia, publicado no GitHub Pages.
- **README de perfil do GitHub** com tipografia em SVG, botões e ícones de stack. Toda imagem leva ao portfólio.
- **Calendário de contribuições que se atualiza sozinho**, no site (ao vivo, pela API pública do GitHub) e no README (gerado de novo todo dia pelo deploy).
- **Currículo** em PDF de 1 página, compatível com ATS, também em inglês, e **revisão de currículo**.
- **LinkedIn:** título, Sobre, experiência, projetos com link, competências e Destaque.
- **Extras:** imagem de compartilhamento do link, sitemap e repositório demonstrativo para projeto privado.

> **English:** an [Agent Skill](https://agentskills.io) that builds a developer's whole professional presence (portfolio site, GitHub profile README, auto-updating contribution graph, ATS-friendly resume and LinkedIn), all linked together. Instructions are in Portuguese.

## Resultado

O exemplo real, feito com esta skill: [portfólio](https://migueldecarlogomes.github.io) e [perfil do GitHub](https://github.com/migueldecarlogomes).

| README de perfil | Portfólio |
|---|---|
| <img src="skills/perfil-dev-completo/exemplos/readme-perfil.png" width="420" alt="README de perfil do GitHub feito com a skill"> | <img src="skills/perfil-dev-completo/exemplos/portfolio-home.png" width="420" alt="Página inicial do portfólio feito com a skill"> |

## Instalar

Com o [GitHub CLI](https://cli.github.com) (2.90 ou mais novo):

```shell
gh skill install migueldecarlogomes/perfil-dev-completo-skill perfil-dev-completo --agent claude-code --scope user
```

Troque `claude-code` pelo seu agente (`github-copilot`, `cursor`, `codex`...). Sem o `gh`, copie a pasta `skills/perfil-dev-completo` para a pasta de skills do seu agente, por exemplo `~/.claude/skills/`.

**Requisitos:** git, Node.js 20+ e GitHub CLI (`gh auth login`). Para ler PRs do Azure DevOps, Azure CLI (opcional, só leitura). Para editar o LinkedIn, um agente com acesso ao navegador.

## Usar

Peça algo como:

- **"Quero atualizar meu perfil profissional completo"**: auditoria dos 4 pilares, entrevista, diagnóstico e construção.
- **"Cria meu portfólio"**, **"refaz meu README do GitHub"**, **"revisa meu currículo"**, **"atualiza meu LinkedIn"**: só o pilar pedido.

A skill trabalha em fases: auditoria, entrevista, diagnóstico, construção e revisão com publicação. No fim, roda um checklist que confere links, números, PDFs, celular e dados sensíveis.

## O que tem dentro

| Pasta | Conteúdo |
|---|---|
| `SKILL.md` | O fluxo, as regras e as outras skills que ela usa em cada etapa (design, acessibilidade, revisão de código, PDF) |
| `references/` | Um guia por entrega: portfólio, README, contribuições ao vivo, currículo, LinkedIn, extras, como conferir o código dos projetos e o checklist final |
| `modelos/` | O código real do exemplo: componentes e páginas do portfólio, scripts que geram os SVGs com fontes de verdade, deploy diário, README e currículos |
| `exemplos/` | Prints do resultado, para o agente comparar |

## Seus dados

- **Nada é inventado:** números, tecnologias e entregas vêm do que você diz e do seu código, e o agente confere antes de publicar.
- **Empresa só leitura:** repositórios e o Azure DevOps da empresa são só lidos. O que vai para lugar público são contagens, nunca título de PR, mensagem de commit ou código.
- **Configuração fora do Git:** dados como organização e e-mail ficam em `scripts/config.local.json`, que está no `.gitignore`.
- **Confirmação antes de publicar:** o agente pede antes de publicar no LinkedIn, fazer push ou mudar a visibilidade de um repositório.

## Licença

MIT. Os ícones de tecnologia vêm de [skillicons.dev](https://skillicons.dev) e do [Devicon](https://devicon.dev) (MIT).