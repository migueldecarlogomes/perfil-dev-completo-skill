# Templates de README de perfil do GitHub

O README de perfil fica no repositório público com o **mesmo nome do usuário** (`username/username`), no arquivo `README.md`.

> **Atenção:** os marcadores `{{ASSIM}}` existem só para orientar a montagem. **Todos** precisam ser substituídos por dados confirmados pelo usuário. Se um dado não existe, **remova a linha ou a seção inteira** — nunca entregue um marcador no resultado final.

## Princípios

1. **Recrutador primeiro.** Em 10 segundos deve ficar claro: quem é, o que faz hoje, stack principal, o que busca.
2. **Curto.** Cabe em ~1 tela e meia. O detalhe fica nos READMEs dos projetos e no portfólio.
3. **Verdadeiro e atual.** Stack = o que o usuário usa e defende numa entrevista. Nada de 30 ícones.
4. **Projetos > estatísticas.** Cards de "linguagens mais usadas" e streaks distorcem o perfil (ex.: um projeto de HTML infla a porcentagem). Se usar, que seja no máximo 1 card, no fim.
5. **Badges com moderação.** No máximo uma linha de badges de stack *ou* uma lista em texto. Nada de contador de visitas, troféus, snake, GIF animado grande.
6. **Acessível.** Imagens com `alt`, links com texto descritivo, funciona no tema claro e escuro.
7. **Mesmo idioma das vagas-alvo.** Se o usuário quer vagas internacionais, considere versão em inglês (ou bilíngue com o inglês primeiro).

## Como escolher o template

| Situação do usuário | Template |
|---|---|
| Estudante/estágio, poucos projetos, quer mostrar evolução | **A — Minimalista** |
| Júnior/estagiário atuando, 2–3 projetos bons | **B — Recrutador (recomendado padrão)** |
| Foco em back-end/dados/infra, quer mostrar profundidade técnica | **C — Técnico com projetos em tabela** |

---

## Template A — Minimalista

```markdown
# Olá, eu sou {{NOME}} 👋

{{CARGO_OU_MOMENTO}} — {{FRASE_CURTA_DO_QUE_FAZ_HOJE}}.
Atualmente {{ESTUDANDO_OU_TRABALHANDO_EM}} e buscando {{OBJETIVO}}.

**Stack:** {{TEC_1}} · {{TEC_2}} · {{TEC_3}} · {{TEC_4}} · {{TEC_5}}

### Projetos em destaque
- **[{{PROJETO_1}}]({{LINK_1}})** — {{PROBLEMA_QUE_RESOLVE_1}}. _{{STACK_1}}_
- **[{{PROJETO_2}}]({{LINK_2}})** — {{PROBLEMA_QUE_RESOLVE_2}}. _{{STACK_2}}_

### Contato
[LinkedIn]({{LINKEDIN_URL}}) · [Portfólio]({{PORTFOLIO_URL}}) · {{EMAIL}}
```

---

## Template B — Recrutador (padrão recomendado)

```markdown
<h1>{{NOME}}</h1>
<p><strong>{{CARGO_ALVO}}</strong> · {{STACK_PRINCIPAL_RESUMIDA}} · {{CIDADE_OU_REMOTO}}</p>

{{2_A_3_LINHAS: o que faz hoje (empresa/estágio/faculdade), que tipo de problema gosta de resolver e o que está buscando.}}

## 🛠️ Stack atual

| Área | Tecnologias |
|---|---|
| Linguagens | {{...}} |
| Back-end | {{...}} |
| Front-end | {{...}} |
| Banco de dados | {{...}} |
| Ferramentas & DevOps | {{Git, Docker, CI, cloud...}} |

<!-- Remova linhas da tabela que não se aplicam. -->

## 🚀 Projetos em destaque

### [{{PROJETO_1}}]({{REPO_1}}) · [demo]({{DEPLOY_1}})
{{Problema real que resolve em 1 frase.}} {{O que foi construído / decisão técnica relevante em 1 frase.}}
`{{TEC}}` `{{TEC}}` `{{TEC}}`

### [{{PROJETO_2}}]({{REPO_2}})
{{Problema}} {{Solução}}
`{{TEC}}` `{{TEC}}`

### [{{PROJETO_3}}]({{REPO_3}})
{{Problema}} {{Solução}}
`{{TEC}}` `{{TEC}}`

## 📌 Agora
- 💼 {{O que faz no trabalho/estágio hoje}}
- 📚 {{O que está estudando agora}}
- 🎯 {{Objetivo: ex. vaga de dev back-end júnior}}

## 📫 Contato
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)]({{LINKEDIN_URL}})
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-111111?style=flat&logo=googlechrome&logoColor=white)]({{PORTFOLIO_URL}})
[![E-mail](https://img.shields.io/badge/E--mail-D14836?style=flat&logo=gmail&logoColor=white)](mailto:{{EMAIL}})
```

---

## Template C — Técnico com projetos em tabela

```markdown
## {{NOME}} — {{CARGO_ALVO}}

{{1 linha: especialidade + contexto atual.}}
{{1 linha: o que busca.}}

**Core:** {{LINGUAGEM}} · {{FRAMEWORK}} · {{BANCO}} · {{MENSAGERIA/CLOUD, se usar}}
**Práticas:** {{testes, CI/CD, code review, Git flow, observabilidade — só o que pratica}}

### Projetos

| Projeto | Problema que resolve | Stack | Links |
|---|---|---|---|
| **{{PROJETO_1}}** | {{...}} | {{...}} | [código]({{REPO_1}}) · [demo]({{DEPLOY_1}}) |
| **{{PROJETO_2}}** | {{...}} | {{...}} | [código]({{REPO_2}}) |
| **{{PROJETO_3}}** | {{...}} | {{...}} | [código]({{REPO_3}}) |

### Destaques técnicos
- {{Decisão técnica ou aprendizado concreto de um projeto (ex.: modelagem do banco, autenticação, filas, cache)}}
- {{Outro, só se for real}}

### Contato
[LinkedIn]({{LINKEDIN_URL}}) · [Portfólio]({{PORTFOLIO_URL}}) · [E-mail](mailto:{{EMAIL}})
```

---

## Extras opcionais (use com parcimônia)

- **Badges de stack** (shields.io, estilo `flat`, uma linha só):
  `![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)`
- **Card único de estatísticas** no rodapé, só se agregar (ex.: perfil muito ativo). Prefira não usar para estágio/júnior.
- **Imagem/banner** só se for leve, com `alt` e legível nos temas claro e escuro.

## Checklist do README de perfil

- [ ] Nenhum `{{MARCADOR}}` restante
- [ ] Cargo, stack e projetos idênticos ao CV e ao LinkedIn
- [ ] Todos os links testados (repos públicos, deploy no ar)
- [ ] Repositórios citados estão fixados no perfil e têm README próprio
- [ ] Bio do perfil (campo "Bio") coerente com a primeira linha do README
- [ ] Renderiza bem no tema claro e escuro e no celular

## README dos repositórios em destaque (bônus)

Estrutura mínima para cada projeto fixado:

~~~~markdown
# {{NOME_DO_PROJETO}}

{{1–2 linhas: o que é e qual problema resolve.}}

🔗 **Demo:** {{DEPLOY}}  <!-- remova se não houver -->

![Print do projeto]({{CAMINHO_DA_IMAGEM}})

## Funcionalidades
- {{...}}

## Stack
{{...}}

## Como rodar
```bash
{{comandos reais de instalação e execução}}
```

## Decisões técnicas / aprendizados
- {{...}}

## Próximos passos
- {{...}}
~~~~
