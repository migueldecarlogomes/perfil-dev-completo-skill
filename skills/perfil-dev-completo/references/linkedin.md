# LinkedIn

Veja o exemplo de textos em `modelos/curriculo/linkedin-exemplo.md`. Para usar o navegador do usuário, leia antes a skill `anthropic-skills:chrome-browser`.

## Antes de editar

- **Permissão:** editar o LinkedIn publica coisas em nome do usuário. Confirme o que vai mudar, a não ser que ele já tenha autorizado no pedido.
- **Avisos à rede:** antes de salvar uma experiência nova, desative "Compartilhar com a rede" se o usuário não quiser avisar os contatos.
- **Leia primeiro:** abra o perfil e leia com `get_page_text`, para saber o que já está lá.

## Campos e o que escrever

| Campo | Regra |
|---|---|
| Título (até 220 caracteres) | Cargo-alvo \| stack principal \| contexto. Ex.: `Desenvolvedor Back-end .NET \| C# · ASP.NET Core · Entity Framework · SQL Server \| Estagiário no BNE`. Ofereça 3 opções |
| Sobre (1.200 a 2.000 caracteres) | Frase de abertura → o que faz hoje → as entregas principais → stack do dia a dia → projeto pessoal → foco → link do portfólio |
| Experiência | Os mesmos fatos do currículo, um pouco mais narrativos: cargo, tipo (Estágio), datas, cidade e 6 a 8 tópicos |
| Projetos | Nome, datas, descrição, competências e **mídia com link** (app e repositório). URL direta: `/in/<u>/details/projects/` |
| Competências | De 10 a 15, as 3 principais primeiro (para back-end .NET: C#, ASP.NET Core, SQL Server) |
| Destaque | Portfólio (link), repositório principal e README de perfil |
| Foto e capa | Foto profissional. Na capa, uma imagem escura com nome e stack ou uma foto trabalhando (pode ser gerada no estilo do portfólio) |
| URL | `linkedin.com/in/<nome>` personalizada |
| Open to Work | Recomende o modo "só recrutadores" se a pessoa estiver empregada |

## Como editar sem quebrar nada (aprendido na prática)

- **Sobre:** é um campo editável que não aceita `form_input`. Clique nele, selecione tudo e digite.
- **Caixas de texto longas** (descrição de projeto): `type` às vezes perde letras. Use `form_input` e leia de volta para conferir.
- **Nova experiência:** o formulário traz "Atualizar título do perfil" marcado e **sobrescreve o título**. Desmarque. Se escapar, restaure o título depois.
- **URL de novo projeto:** `/details/projects/edit/forms/new` deu erro. Use o botão "Adicionar projeto novo", ou `/add-edit/PROJECT/`.
- **Link num projeto:** "Adicionar conteúdo de mídia" → "Adicionar link" → cole a URL → "Adicionar". Se a prévia falhar, clique em "Tente novamente". Depois troque o título por um limpo ("Repositório demonstrativo do X no GitHub") e escreva uma descrição de 1 linha → Salvar → Salvar.
- **Verificar:** recarregue o perfil e confira o título e a seção editada com `get_page_text`.
- **Feche a aba** que você abriu.

## O que fica com o usuário

- Competências, porque a ordem é manual e às vezes pede confirmação.
- Destaque.
- Foto e capa.
- Open to Work.
- Pedir recomendações ao gestor ou aos colegas de equipe.

Entregue essas coisas como checklist, com o texto pronto para colar.
