# Verificar o que um projeto faz de verdade

Antes de descrever um projeto (portfólio, README, currículo, LinkedIn), leia o código. Os comandos abaixo estão em PowerShell, mas dá para adaptar para bash.

## Panorama

```powershell
$r = "C:\caminho\do\repo"
git -C $r remote -v | Select -First 1                      # qual repositório no GitHub ou Azure
git -C $r log --no-merges --format="%ad %s" --date=short -30 # o que foi feito por último
Get-ChildItem $r -Directory | % Name                         # estrutura de pastas
Get-ChildItem "$r\docs" -ErrorAction SilentlyContinue        # ARQUITETURA.md, PRODUTO.md etc. são ouro
Get-Content "$r\package.json", "$r\*.csproj" -ErrorAction SilentlyContinue | Select-String '"(dependencies|scripts)"|PackageReference' -Context 0,30
```

## Números (sempre por comando, nunca no chute)

| O que | Como contar |
|---|---|
| Rotas de API Node/Hono/Express | `Select-String -Pattern '\.(get\|post\|put\|patch\|delete)\(\s*["''`]/'` nos `.ts` fora de `node_modules` e `tests` |
| Rotas ASP.NET | `Select-String -Pattern '\[(HttpGet\|HttpPost\|HttpPut\|HttpPatch\|HttpDelete)'` nos `.cs` |
| Módulos | `(Get-ChildItem <pasta-modules> -Directory).Count` |
| Testes | `Select-String -Pattern '^\s*(test\|it\|Fact\|Theory)\b\|\[Fact\]\|\[Theory\]'` nos arquivos de teste, um total por arquivo |
| Commits do usuário | `git log --all --no-merges -i --author="<nome ou e-mail>" --oneline \| Measure` |
| Pull requests (Azure) | `az repos pr list --org <org> --project <p> --creator <email> --status completed --top 2000` e contar. **Só leitura** |
| Pull requests (GitHub) | `gh search prs --author <u> --merged --json repository --limit 1000` |

Em `Get-ChildItem -Recurse`, exclua `node_modules`, `bin`, `obj` e `dist`. Se o `Get-ChildItem` travar num caminho longo, use `-ErrorAction SilentlyContinue`.

## Palavras-chave de arquitetura

Procure as tecnologias citadas e confirme cada uma. Exemplos que já foram usados:

```powershell
foreach ($k in "postgis","pg_cron","row level security","openstreetmap","zod","hono","expo","pwa|service worker","apk","jwt","signalr","hangfire","redis","docker") {
  "$k : " + (Get-ChildItem $r -Recurse -File -Include *.ts,*.tsx,*.cs,*.sql,*.json,*.md -ErrorAction SilentlyContinue |
    ? FullName -notmatch 'node_modules|bin|obj' | Select-String -Pattern $k -List | Measure).Count
}
```

Zero ocorrências quer dizer que a afirmação sai do texto, ou que você pergunta ao usuário.

## Entregas de estágio (repositório da empresa)

1. Liste os assuntos dos commits do próprio usuário: `git log --author=... --format=%s`.
2. Agrupe em áreas, por exemplo "Organograma e equipes", "Cadastro e importação", "Indicadores".
3. Descreva cada entrega com as suas palavras, em linguagem de negócio. Nunca copie o assunto do commit para um lugar público.
4. Mostre a lista ao usuário e confirme antes de publicar. Ele decide o que pode sair, inclusive o nome do sistema.
