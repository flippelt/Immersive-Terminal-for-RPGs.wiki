# Commands · Comandos

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

![`help` opens a movable cheat-sheet of every command](images/help-popup.png)

---

## English

### Commands available in every system

| Command | Action |
|---|---|
| `help` | movable cheat-sheet popup with this scenario's aliases (see [Popup-driven flows](#popup-driven-flows) below) |
| `ls [path]` · `cd <path>` · `cat <file>` · `pwd` | filesystem navigation |
| `grep <term> [path]` · `find <name>` | search content / filenames |
| `check <file>` | scan a file's posture — lock, brute-force & surveillance (see [Cinematics](Cinematics#recon-scan-check-checkdc)) |
| `crack <file>` | brute-force a locked file (progress bar) |
| `decrypt <file>` | recover the key via the cipher minigame (see [Locked Files](Locked-Files#decrypt-minigame)); falls back to password unlock if the file has no game |
| `unlock <file> [key]` | unlock with a known password; omit `key` for the secure dialog |
| `query <question>` (alias `ask`) | interface with the system AI (see [Dialog](Authoring-Scenarios#dialog-conversational-query)) |
| `theme [id]` | switch system |
| `scenario [list\|load <id>]` | switch campaign within a system |
| `loadscenario [url]` | load a custom scenario (URL, or paste JSON — see [Custom Scenarios](Custom-Scenarios)) |
| `sharescenario` | copy a link that embeds the loaded custom scenario |
| `volume [0-100\|mute\|unmute]` | audio level |
| `hum [on\|off]` | ambient CRT hum (off by default) |
| `selfdestruct` (alias `destruct`) | arm the self-destruct popup (if the scenario defines it) |
| `reset` | wipe this scenario's unlock progress |
| `whoami` · `date` · `motd` · `clear` · `reboot` | utilities |

Each scenario also adds its own commands — e.g. `vk`/`enhance` in Blade Runner,
`pipboy`/`rads` in Fallout, `trace`/`deploy` in Cyberpunk. These are declared in
the scenario's `commands` block (see [Authoring: Scenarios](Authoring-Scenarios)).

**Themed aliases:** a scenario may map its own verb onto a built-in via an
`aliases` block, so the recon scan reads in-fiction — `audit` (IBM), `auspex`
(Warhammer), `scan`/`probe` (Cyberpunk/Blade Runner) all resolve to `check`.
The aliases are listed directly under their canonical command in the `help`
popup, so the cheat sheet teaches each scenario's verbs.

### Popup-driven flows

Several commands hand off to a popup instead of dumping output inline:

- **`help`** opens a movable, resizable cheat sheet on desktop (centered modal
  with a backdrop on mobile). It lists every command and surfaces the current
  scenario's `aliases` under the canonical row — `(also: auspex, scrutinize)`
  under `check` in Warhammer, `audit` under `check` in IBM, and so on. **The
  prompt stays interactive behind the desktop popup**, so you can keep typing
  while the cheat sheet is open.
- **`cat <unlocked-file>`** opens the file in the CRT viewer popup (the same
  cinematic popup the decrypt minigame win uses).
- **`crack` / `unlock`** on success automatically open the freshly unlocked
  file in the viewer the moment the progress bar finishes — no need to type
  `cat` after.
- **`crack` / `unlock` / `decrypt`** failures (hardened-file crack, wrong key,
  failed crack roll, decrypt minigame loss) show a quick acknowledge popup.
  **Any tracer time penalty waits for the popup to close**, so the trace
  doesn't bleed seconds while you're still reading the message.
- **`decrypt`** opens with an optional luck-roll popup above the wordle —
  one shot per file, d20 outcome, ranges from "lose 2 attempts" on a
  crit-fail to "reveal 3 letters" on a natural 20 (full details in
  [Locked Files → Luck roll](Locked-Files#luck-roll)).

All popups close with **`Esc`**, the **`×`** button, or clicking the backdrop.
The help popup additionally lets you **drag the header** to move it (desktop
only) and **drag the bottom-right corner** to resize.

### Shortcuts and UI

- **↑/↓** browse command history · **Tab** completes commands and filenames · **`Ctrl+L`** clears the screen.
- Theme switcher at the bottom (a `▴ <system>` button that opens the menu) · audio toggle bottom-right.

### GM mode

**`Ctrl+Shift+G`** (or the `gm` command) toggles **GM mode**:

- Locked files show their **password in `ls`** and their **content in `cat`**, without affecting what players see.
- Session-only — it resets on reload.
- Each system in the switcher gains a `×`/`+` toggle to **disable/enable the theme for players**. Disabled themes disappear from the switcher outside GM mode (the choice is saved).
- **`gmsheet`** (GM mode only) dumps every locked file in the scenario with its password/DC for quick prep.

### Load a campaign from the URL

Handy for a GM bookmark:

```
.../?theme=cprd&scenario=heimdall
```

---

## Português

### Comandos disponíveis em todos os sistemas

| Comando | Ação |
|---|---|
| `help` | popup-colinha móvel com os aliases deste cenário (veja [Fluxos via popup](#fluxos-via-popup) abaixo) |
| `ls [path]` · `cd <path>` · `cat <file>` · `pwd` | navegação no filesystem |
| `grep <termo> [path]` · `find <nome>` | busca conteúdo / nomes de arquivo |
| `check <file>` | escaneia a postura do arquivo — trava, força-bruta e vigilância (veja [Cinematografia](Cinematics#recon-scan-check-checkdc)) |
| `crack <file>` | força bruta em arquivo trancado (barra de progresso) |
| `decrypt <file>` | recupera a chave no minigame de cifra (veja [Arquivos Trancados](Locked-Files#decrypt-minigame)); cai no unlock por senha se o arquivo não tiver game |
| `unlock <file> [key]` | desbloqueia com a senha conhecida; sem `key` abre o modal seguro |
| `query <pergunta>` (alias `ask`) | conversa com a IA do sistema (veja [Dialog](Authoring-Scenarios#dialog-conversational-query)) |
| `theme [id]` | troca de sistema |
| `scenario [list\|load <id>]` | troca de campanha dentro do sistema |
| `loadscenario [url]` | carrega um cenário custom (URL, ou cola JSON — veja [Cenários Custom](Custom-Scenarios)) |
| `sharescenario` | copia um link que embute o cenário custom carregado |
| `volume [0-100\|mute\|unmute]` | nível de áudio |
| `hum [on\|off]` | hum ambiente de CRT (desligado por padrão) |
| `selfdestruct` (alias `destruct`) | arma o popup de autodestruição (se o cenário definir) |
| `reset` | apaga o progresso de desbloqueio do cenário |
| `whoami` · `date` · `motd` · `clear` · `reboot` | utilitários |

**Aliases temáticos:** um cenário pode mapear seu próprio verbo num built-in via
bloco `aliases`, pro recon soar in-fiction — `audit` (IBM), `auspex` (Warhammer),
`scan`/`probe` (Cyberpunk/Blade Runner) resolvem pra `check`. Os aliases
aparecem listados embaixo do comando canônico no popup do `help`, então a
colinha ensina os verbos de cada cenário.

Cada cenário ainda adiciona comandos próprios — ex.: `vk`/`enhance` no Blade
Runner, `pipboy`/`rads` no Fallout, `trace`/`deploy` no Cyberpunk. Eles são
declarados no bloco `commands` do cenário (veja [Autoria: Cenários](Authoring-Scenarios)).

### Fluxos via popup

Vários comandos abrem um popup em vez de despejar a saída inline:

- **`help`** abre uma colinha móvel e redimensionável no desktop (modal
  centralizado com backdrop no mobile). Lista todos os comandos e exibe os
  `aliases` do cenário atual sob a linha canônica — `(também: auspex,
  scrutinize)` sob `check` no Warhammer, `audit` sob `check` no IBM, etc. **O
  prompt continua ativo atrás do popup no desktop**, então dá pra continuar
  digitando enquanto a colinha está aberta.
- **`cat <arquivo-desbloqueado>`** abre o arquivo no viewer CRT (o mesmo
  popup cinematográfico que o minigame de decrypt usa ao vencer).
- **`crack` / `unlock`** no sucesso abrem automaticamente o arquivo recém-
  desbloqueado no viewer no instante em que a barra de progresso termina —
  sem precisar digitar `cat` depois.
- Falhas de **`crack` / `unlock` / `decrypt`** (arquivo hardened, senha
  errada, rolagem perdida, minigame de cifra perdido) mostram um popup
  rápido de confirmação. **Qualquer penalidade de tempo do tracer só é
  aplicada depois do popup fechar**, então o trace não consome segundos
  enquanto você lê a mensagem.
- **`decrypt`** abre com um popup opcional de rolagem de sorte acima do
  wordle — uma chance por arquivo, resultado em d20, indo de "perde 2
  tentativas" no crítico de falha a "revela 3 letras" no 20 natural
  (detalhes em [Arquivos Trancados → Rolagem de sorte](Locked-Files#luck-roll)).

Todos os popups fecham com **`Esc`**, o botão **`×`** ou clicando no backdrop.
O popup do `help` ainda permite **arrastar o cabeçalho** pra mover (só
desktop) e **arrastar o canto inferior direito** pra redimensionar.

### Atalhos e UI

- **↑/↓** navegam o histórico · **Tab** completa comandos e nomes de arquivo · **`Ctrl+L`** limpa a tela.
- Switcher de tema embaixo (botão `▴ <sistema>` que abre o menu) · toggle de áudio no canto inferior direito.

### Modo Mestre

**`Ctrl+Shift+G`** (ou o comando `gm`) liga o **Modo Mestre**:

- Arquivos trancados mostram a **senha no `ls`** e o **conteúdo no `cat`**, sem afetar o que os jogadores veem.
- Sessão-only — reseta ao recarregar.
- Cada sistema no switcher ganha um `×`/`+` pra **desativar/ativar o tema para os jogadores**. Temas desativados somem do switcher fora do Modo Mestre (a escolha fica salva).
- **`gmsheet`** (só no Modo Mestre) despeja todos os arquivos trancados do cenário com senha/DC pra prep rápida.

### Carregar uma campanha pela URL

Útil pra bookmark do GM:

```
.../?theme=cprd&scenario=heimdall
```
