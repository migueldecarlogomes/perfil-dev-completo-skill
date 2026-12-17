# Extras que fazem diferença

Ofereça os extras depois que os 4 pilares estiverem prontos. Eles são rápidos e quase ninguém faz.

## 1. Imagem de compartilhamento (Open Graph)

Quando o link do portfólio é colado no LinkedIn, no WhatsApp ou no Slack, aparece um cartão com imagem. Sem ela, aparece um cartão vazio.

1. **Gerar a imagem:** `public/og.png`, com 1200x630.
   - Mesmo visual do banner do README: nome, cargo, trecho de código e cor de destaque.
   - Pode sair do mesmo gerador de SVG, convertido em PNG com o Edge:
     ```powershell
     & $edge --headless=new --hide-scrollbars --window-size=1200,630 --screenshot="public\og.png" "file:///.../og.svg"
     ```
2. **Configurar no `layout.tsx`:**
   ```ts
   metadataBase: new URL("https://<u>.github.io"),
   openGraph: { type: "website", locale: "pt_BR", url: "/", siteName: nome, images: [{ url: "/og.png", width: 1200, height: 630 }] },
   twitter: { card: "summary_large_image" },
   ```
3. **Conferir:** baixe o HTML publicado e procure `og:image`. O cache do LinkedIn se atualiza pelo Post Inspector.

## 2. Sitemap e robots

O sitemap e o robots ajudam o Google a achar todas as páginas.

- **`src/app/sitemap.ts`:** liste `/`, `/projetos/`, `/stack/`, `/contribuicoes/` e cada projeto e tecnologia, a partir dos dados.
- **`src/app/robots.ts`:** liberar tudo e apontar para o sitemap.
- **Static export:** os dois arquivos precisam de `export const dynamic = "force-static"`.

## 3. Currículo em inglês

Veja `curriculo.md`. Linke no portfólio, ao lado do currículo em português.

## 4. Repositório demonstrativo para projeto privado

Serve quando o código não pode ser aberto, mas o recrutador precisa ver que o projeto existe.

- **Repositórios:** o privado guarda o código (ex.: `Bardie-App`). O público (ex.: `Bardie`) tem a mesma árvore de pastas, um README por pasta explicando o que ela faz, a arquitetura e os prints, e nenhum código.
- **README do repositório público:**
  - logo, nome e frase;
  - selos "Abrir o app" e status;
  - um aviso `> [!NOTE]` dizendo que é demonstrativo;
  - "A ideia", tabela "O que dá pra fazer", árvore da estrutura e stack.
- **Onde aparece:** o portfólio linka os dois ("Abrir o app" e "Repositório demonstrativo"). O cartão do README de perfil vai para a página do portfólio, não para o repositório demonstrativo.

## 5. Checklist de GitHub

- Bio do perfil: o mesmo título do LinkedIn, mais curto.
- Site: o portfólio.
- Cidade e empresa preenchidas.
- 2 a 4 repositórios fixados.
- Cada repositório fixado tem descrição, tópicos, README com prints e link do app (campo "Website" do repositório).
- Repositórios de exercício e testes ficam privados.

## 6. Manutenção (avise o usuário)

- Rode o script de contribuições do trabalho uma vez por mês.
- Atualize o "Agora" e o currículo a cada mudança de período ou de projeto.
- O agendamento do deploy para depois de 60 dias sem commit. Reative no GitHub se chegar o e-mail.
