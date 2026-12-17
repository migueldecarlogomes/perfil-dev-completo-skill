# Contribuições que se atualizam sozinhas

Objetivo: o calendário de contribuições do portfólio e do README nunca fica desatualizado, e não depende de o usuário lembrar de rodar nada.

## Fontes

1. **GitHub (automática):** API pública e gratuita, que pode ser chamada direto do navegador:
   - endereço: `https://github-contributions-api.jogruber.de/v4/<usuario>?y=last`;
   - devolve `contributions[{date,count}]`, o mesmo gráfico do perfil, com as contribuições privadas se o usuário ativou "Private contributions" no perfil.
2. **Trabalho fora do GitHub (manual, só contagens):** commits em repositórios da empresa (Azure DevOps, GitLab) e PRs do Azure.
   - O script local `gerar-contribuicoes.mjs` lê o Git local e `az repos pr list`, **somente leitura**.
   - Ele grava em `src/data/contribuicoes.json` só contagens: `dias`, `diasEstagio`, `prsPorMes` e `projetos{commits,prs,porMes}`.
   - A configuração com organização e e-mail fica em `scripts/config.local.json`, que está no `.gitignore`. O `config.exemplo.json` vai para o repositório.

## Peças (todas em `modelos/`)

| Arquivo | Papel |
|---|---|
| `scripts/dados-github.mjs` | Busca a API e grava `src/data/github.json` `{atualizadoEm, dias}`. Se a API falhar, usa o último arquivo salvo |
| `scripts/atualizar-github.mjs` | Chama a busca e depois `gerar-svgs.mjs`. Roda no deploy |
| `scripts/gerar-contribuicoes.mjs` | Script local: Git, GitHub e Azure. No fim chama `atualizar-github.mjs` |
| `scripts/gerar-svgs.mjs` | Desenha `public/contribuicoes.svg` |
| `scripts/deploy.yml` | Deploy em todo push **e** todo dia (`schedule: cron "0 9 * * *"`, 6h de Brasília). Roda `atualizar-github.mjs` antes do build |
| `portfolio/lib/contribuicoes.ts` | `juntar()`, `resumo()` (total do último ano, dias ativos, sequência atual, recorde, início do calendário) |
| `portfolio/components/ContribuicoesAoVivo.tsx` | Componente de cliente: abre com os dados do build e, no navegador, busca a API e soma com `diasEstagio` |

## Desenho do `contribuicoes.svg`

- Não leva título dentro: o README já tem o título "Contribuições".
- No lugar, três abinhas:
  - "**N** contribuições no último ano", preenchida;
  - "**N dias** seguidos agora";
  - "**N** dias com contribuição".
- O calendário começa no mês da primeira contribuição, ou 12 meses atrás se isso for antes. Assim ele cresce sozinho sem ficar com metade vazia.
- O rodapé diz "atualizado sozinho todo dia • dd/mm/aaaa". A data é a prova de que a imagem se atualiza.
- **Nunca** escreva "desde junho" ou outra data fixa. Use janelas que andam sozinhas ("no último ano").

## Cuidados

- **Contagem dupla:** um repositório que é lido no Git local **e** está no GitHub entra em `ignorarNoGithub`. A API do GitHub não lê o Azure, então ali não há duplicação.
- **Contribuição não é commit:** a API conta também PRs e issues. Use a palavra "contribuições" para o total, e "commits" e "PRs" só nos números por projeto.
- **Automação parada:** o GitHub pausa o agendamento depois de 60 dias sem atividade no repositório. Avise o usuário.
- **Dados da empresa:** os números do estágio só mudam quando o usuário roda o script local. Sugira rodar uma vez por mês, e depois fazer commit e push.
- **Teste:** rode `node scripts/atualizar-github.mjs`. A saída "✓ GitHub: N contribuições" tem que bater com o perfil. No navegador, o texto "Ao vivo" aparece depois do carregamento.
