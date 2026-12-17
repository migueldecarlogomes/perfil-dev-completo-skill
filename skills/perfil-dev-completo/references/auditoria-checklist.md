# Checklist de auditoria — Career 360

Use na Fase 1 (leitura) e na Fase 3 (diagnóstico). Para cada item, classifique:

- ✅ **OK** — manter
- ⚠️ **Fraco** — existe, mas precisa melhorar
- ❌ **Ausente / errado** — corrigir com prioridade
- 🕒 **Desatualizado** — era verdade, não é mais (ou não dá para saber)

Severidade para o plano de ação: **Alta** (bloqueia triagem ou contradiz outro pilar), **Média** (reduz impacto), **Baixa** (polimento).

---

## 1. Coerência entre pilares (avaliar primeiro)

| Critério | O que verificar |
|---|---|
| Cargo/momento atual | CV, LinkedIn (headline + experiência atual), README e portfólio dizem a mesma coisa? (ex.: "Estagiário de Back-end" em todos) |
| Stack principal | As 3–5 tecnologias centrais aparecem nos 4 pilares? Alguma aparece só em um lugar (sinal de exagero ou de esquecimento)? |
| Projetos em destaque | Os mesmos 2–3 projetos aparecem no CV, LinkedIn (Projetos/Destaque), README e portfólio? |
| Datas | Datas de início/fim batem entre CV e LinkedIn? Há "atual" em algo encerrado? |
| Formação | Curso, instituição e período/previsão de conclusão consistentes? |
| Links cruzados | CV → LinkedIn/GitHub/portfólio; LinkedIn → GitHub/portfólio; README → LinkedIn/portfólio; portfólio → CV/GitHub/LinkedIn. Todos funcionam? |
| Nome e identidade | Mesmo nome profissional, mesma foto (ou coerente), mesmo e-mail de contato |
| Objetivo | O objetivo declarado (estágio, júnior, back-end…) é o mesmo em todos os lugares? |

## 2. Sinais de desatualização

- Última edição/commit há mais de ~6 meses nos repositórios destacados
- Período da faculdade ou previsão de formatura vencida
- Experiência atual que não aparece em lugar nenhum
- Tecnologias antigas em destaque e as atuais ausentes
- Certificações/cursos citados sem data ou muito antigos como destaque principal
- Portfólio com projetos de tutorial como destaque, enquanto existem projetos reais mais novos
- Links de deploy fora do ar (Heroku free, domínios expirados)
- Foto/banner muito antigos ou ausentes

---

## 3. Currículo (CV)

**Estrutura e ATS**
- [ ] 1 página (estágio/júnior) ou até 2 (experientes)
- [ ] Coluna única, sem tabelas, caixas de texto, ícones, imagens ou barras de "nível de habilidade"
- [ ] Títulos de seção padrão (Resumo, Experiência, Projetos, Formação, Habilidades, Certificações, Idiomas)
- [ ] Fonte legível, sem cores fortes; exporta em PDF com texto selecionável
- [ ] Nome do arquivo profissional (ex.: `nome-sobrenome-cv.pdf`)

**Cabeçalho**
- [ ] Nome, cargo-alvo, cidade/modelo de trabalho, e-mail profissional
- [ ] Links clicáveis de LinkedIn (URL personalizada), GitHub e portfólio
- [ ] Sem dados desnecessários (CPF, RG, estado civil, data de nascimento, foto — salvo exigência local)

**Resumo**
- [ ] 2–3 linhas: quem é + stack + objetivo
- [ ] Sem clichês ("proativo", "apaixonado", "busco crescer")

**Experiência**
- [ ] Ordem cronológica reversa, datas `mm/aaaa`
- [ ] 3–5 bullets por posição no padrão **Verbo + Contexto/Tecnologia + Resultado**
- [ ] Resultado real (número só se confirmado; senão, impacto qualitativo verdadeiro)
- [ ] Descreve o que *você* fez, não as responsabilidades genéricas do cargo
- [ ] Experiências não técnicas resumidas (1–2 bullets) destacando habilidades transferíveis

**Projetos**
- [ ] 2–4 projetos com nome, stack, problema resolvido e link
- [ ] Para estágio/júnior, projetos aparecem antes de experiência não relacionada

**Habilidades**
- [ ] Agrupadas (Linguagens · Frameworks · Bancos de dados · Ferramentas/DevOps · Práticas)
- [ ] Só o que o usuário consegue defender numa entrevista técnica
- [ ] Palavras-chave da vaga-alvo presentes

**Formação / Certificações / Idiomas**
- [ ] Curso, instituição, período ou previsão de conclusão
- [ ] Certificações relevantes com data
- [ ] Idiomas com nível honesto

## 4. LinkedIn

- [ ] **Foto** profissional, rosto visível, fundo neutro
- [ ] **Banner** coerente com a área (não o padrão azul)
- [ ] **Headline** com cargo-alvo + stack + contexto (não só "Estudante na Universidade X")
- [ ] **URL personalizada** (`linkedin.com/in/nome-sobrenome`)
- [ ] **Localização** e preferências de trabalho corretas
- [ ] **Open to Work** configurado conforme o objetivo (visível só para recrutadores ou público)
- [ ] **Sobre**: gancho, o que faz hoje, stack, projetos/resultados, o que busca, contato; sem clichês
- [ ] **Destaque**: portfólio, repositório principal ou README, post técnico relevante
- [ ] **Experiência** atual presente, com descrição e competências vinculadas
- [ ] **Projetos** com link para repo/deploy
- [ ] **Competências**: 10–15 relevantes, top 3 alinhadas ao objetivo
- [ ] **Formação** e **certificações** com datas
- [ ] Atividade recente (opcional, mas soma): posts ou comentários técnicos

## 5. Portfólio

**Teste dos 10 segundos** — no topo da página, sem rolar:
- [ ] Nome
- [ ] Cargo/área (ex.: "Desenvolvedor Back-end")
- [ ] Stack principal
- [ ] CTA claro (ver projetos, baixar CV, contato)

**Projetos**
- [ ] Os mais fortes primeiro (2–4, não 15)
- [ ] Cada card: problema → solução → stack → links demo e código
- [ ] Imagens/prints reais do projeto
- [ ] Links funcionando

**Geral**
- [ ] Links visíveis para CV, GitHub, LinkedIn
- [ ] Responsivo (abre bem no celular)
- [ ] Carrega rápido; sem erros no console
- [ ] Domínio próprio ou URL limpa
- [ ] Texto revisado (ortografia, consistência de idioma)
- [ ] Sem seções vazias ou "em breve"

## 6. GitHub — perfil e repositórios

**Perfil**
- [ ] Foto e nome iguais aos do LinkedIn
- [ ] Bio curta (cargo + stack) e links (portfólio/LinkedIn)
- [ ] README de perfil (repo `username/username`) existe
- [ ] 4–6 repositórios fixados, alinhados ao objetivo
- [ ] Gráfico de contribuições com atividade recente (não precisa ser diário)

**README de perfil**
- [ ] Apresentação em 2–3 linhas (quem é, o que faz hoje, o que busca)
- [ ] Stack atual organizada por categoria; nada que o usuário não use
- [ ] 2–3 projetos em destaque com link e problema resolvido
- [ ] Contato
- [ ] Visual limpo: poucos badges, sem contador de visitas, troféus, GIFs e widgets em excesso
- [ ] Sem links quebrados nem estatísticas de linguagem enganosas como destaque principal

**Repositórios em destaque** (Tech Lead)
- [ ] Descrição curta + topics preenchidos
- [ ] README com: o que é, problema que resolve, stack, como rodar, prints/GIF, link de deploy
- [ ] Estrutura de pastas organizada; sem `node_modules`, `.env` ou credenciais commitadas
- [ ] `.gitignore` adequado; licença quando fizer sentido
- [ ] Histórico de commits com mensagens descritivas (idealmente Conventional Commits)
- [ ] Uso de branches/PRs quando aplicável
- [ ] Testes (ao menos alguns) e/ou CI básico (GitHub Actions)
- [ ] Deploy funcionando quando o projeto for web/API
- [ ] Código sem warnings óbvios, com lint/format configurado

---

## 7. Lacunas profissionais (para "O que melhorar como profissional")

Compare com o nível desejado:

| Nível | Expectativa mínima comum |
|---|---|
| **Estágio** | Lógica + 1 linguagem; Git básico; 2–3 projetos próprios documentados; vontade de aprender demonstrada |
| **Júnior** | 1 stack sólida; Git com branches/PRs; consumir e criar APIs; SQL; pelo menos 1 projeto com deploy e testes; README bem feitos |
| **Pleno** | Autonomia; decisões de arquitetura; testes e CI como padrão; observabilidade; mentoria; impacto mensurável |

Categorias para apontar lacunas: fundamentos técnicos · testes · deploy/cloud · banco de dados · Git/colaboração · documentação · comunicação técnica (escrever README, explicar decisões) · inglês.

Cada lacuna deve vir com **1 ação concreta e verificável** (ex.: "adicionar testes de integração na API X com Jest e rodar no GitHub Actions"), não com conselho genérico.
