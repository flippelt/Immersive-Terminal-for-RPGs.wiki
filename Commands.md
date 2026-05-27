# Commands · Comandos

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

---

## English

### Commands available in every system

| Command | Action |
|---|---|
| `help` | command list |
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
| `help` | lista de comandos |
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
`scan`/`probe` (Cyberpunk/Blade Runner) resolvem pra `check`.

Cada cenário ainda adiciona comandos próprios — ex.: `vk`/`enhance` no Blade
Runner, `pipboy`/`rads` no Fallout, `trace`/`deploy` no Cyberpunk. Eles são
declarados no bloco `commands` do cenário (veja [Autoria: Cenários](Authoring-Scenarios)).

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
