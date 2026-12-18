# Modelos

Estes são os arquivos reais do perfil do Miguel de Carlo Gomes, em produção em https://migueldecarlogomes.github.io e https://github.com/migueldecarlogomes. Use-os como ponto de partida e **troque todos os dados pessoais**: nome, links, e-mail, projetos, cores de destaque e o usuário do GitHub em `dados-github.mjs`.

| Pasta | O que tem |
|---|---|
| `portfolio/app/` | `globals.css` (tokens do tema), `layout.tsx`, `page.tsx` (home), páginas e views cliente `*-conteudo.tsx` (copie como `Conteudo.tsx` na pasta da rota) de projetos, stack e contribuições, `next.config.ts`, `package.json` |
| `portfolio/components/` | `Idioma` (seletor PT/EN), `LinhaProjeto`, `IconeTec`, `Resposta` (bloco de API), `Calendario`, `ContribuicoesAoVivo`, `Barras`, `Cabecalho`, `Rodape` |
| `portfolio/lib/` | `contribuicoes.ts` (semanas do calendário, juntar fontes, resumo ao vivo) |
| `portfolio/data/` | `perfil.ts`, `projetos.ts`, `stack.ts`, `en.ts` (tradução em inglês): o formato dos dados |
| `scripts/` | Gerador de SVGs com fontes de verdade, contribuições (GitHub + Git local + Azure), `deploy.yml` com execução diária, `config.exemplo.json` |
| `readme/README.md` | README de perfil completo |
| `curriculo/` | `cv.html` (vira PDF de 1 página) e os textos do LinkedIn |

Os prints do resultado estão em `../exemplos/`. Compare o seu resultado com eles antes de entregar.
