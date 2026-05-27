# Authoring: Scenarios · Autoria: Cenários

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

For locked files (front-matter, `crack`/`decrypt`, difficulty rolls) see
[Locked Files](Locked-Files). For events/self-destruct/tracer see
[Cinematics](Cinematics).

---

## English

A scenario is a **folder**: metadata in `scenario.json`, and the terminal files
as **real files** inside `files/`. The loader discovers everything on its own —
adding a file to the terminal = drop a file in the folder.

```
src/themes/scenarios/<theme>/<id>/
  scenario.json              ← motd, commands, overrides, login, events
  files/
    document.md              → becomes /document.md  (rendered as markdown)
    logs/report.log          → becomes /logs/report.log  (raw text)
    vault/secret.dat         → locked file (front-matter at the top)
```

Directories are inferred from the tree. The scenario shows up automatically in
`scenario list`.

### `scenario.json`

```jsonc
{
  "name": "Campaign label",
  "motd": [ "lines shown after the banner" ],
  "commands": {                       // custom commands return static lines
    "my-command": [ "line 1", { "text": "line 2", "type": "err" } ]
  }
}
```

A scenario can override `boot`, `user`, `header`, `prompt`, and `locks` from the
theme. Line `type`: `normal` · `ok` · `err` · `muted` · `user`.

### Markdown rendering

`.md` files go through a markdown layer in `cat` (cinematic); any other
extension (`.log`, `.dat`, ...) prints **raw**, like a data dump. Line-level
markdown support:

- `# Title` / `## Sub` → accent highlight, UPPERCASED
- `---` → divider line
- `> quote` → indented with `▌`
- `- item` → `•` bullet
- `**bold**` → UPPERCASED inline · `*italic*` / `` `code` `` → markers stripped

### Login gate (optional)

A scenario can require authentication before the terminal unlocks — a masked
dialog appears after boot, and the `motd` is withheld until access is granted.

```jsonc
"login": {
  "title": "HALDEN CYBERNETICS // AUTHORIZED USERS ONLY",
  "label": "password:",
  "password": "HALDEN",
  "granted": "Welcome back, Dr. Halden.",
  "denied": "ACCESS DENIED."
}
```

---

## Português

Um cenário é uma **pasta**: metadata num `scenario.json` e os arquivos do
terminal como **arquivos reais** dentro de `files/`. O loader descobre tudo
sozinho — adicionar um arquivo ao terminal = soltar um arquivo na pasta.

```
src/themes/scenarios/<tema>/<id>/
  scenario.json              ← motd, commands, overrides, login, events
  files/
    documento.md             → vira /documento.md  (renderizado como markdown)
    logs/relatorio.log       → vira /logs/relatorio.log  (texto cru)
    cofre/segredo.dat        → arquivo trancado (front-matter no topo)
```

Diretórios são inferidos da árvore. O cenário aparece automaticamente em
`scenario list`.

### `scenario.json`

```jsonc
{
  "name": "Rótulo da campanha",
  "motd": [ "linhas mostradas após o banner" ],
  "commands": {                       // comandos custom retornam linhas estáticas
    "meu-comando": [ "linha 1", { "text": "linha 2", "type": "err" } ]
  }
}
```

Um cenário pode sobrescrever `boot`, `user`, `header`, `prompt` e `locks` do
tema. `type` de linha: `normal` · `ok` · `err` · `muted` · `user`.

### Renderização markdown

Arquivos `.md` passam por um renderizador de markdown no `cat` (cinematográfico);
qualquer outra extensão (`.log`, `.dat`, ...) imprime **cru**, como um dump de
dados. Suporte de markdown (nível de linha):

- `# Título` / `## Sub` → destaque em accent, MAIÚSCULO
- `---` → linha divisória
- `> citação` → recuo com `▌`
- `- item` → bullet `•`
- `**negrito**` → MAIÚSCULO inline · `*itálico*` / `` `código` `` → marcadores removidos

### Login (opcional)

Um cenário pode exigir autenticação antes de liberar o terminal — abre um
diálogo mascarado após o boot, e o `motd` só aparece depois do acesso concedido.

```jsonc
"login": {
  "title": "HALDEN CYBERNETICS // AUTHORIZED USERS ONLY",
  "label": "password:",
  "password": "HALDEN",
  "granted": "Welcome back, Dr. Halden.",
  "denied": "ACCESS DENIED."
}
```
