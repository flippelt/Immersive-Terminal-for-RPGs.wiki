# Locked Files · Arquivos Trancados

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

---

## English

- **Open file** = just the text. Create `files/note.md` with the content.
- **Locked file** = a front-matter block (`---`) at the top + content:

```
---
locked: true
password: swordfish            # enables decrypt
crackable: true                # false = decrypt only
crackTime: 8000                # ms (per-file override)
decryptTime: 1500
lockLabel: BYPASSING ICE       # crack progress-bar label
decryptLabel: RESOLVING KEY
crackSuccessMessage: ACCESS GRANTED.
crackFailMessage: encryption too strong   # if crackable=false
crackDC: 12                    # difficulty check: crack opens a roll dialog
crackAttempts: 3               # lives before lockout (default 3)
reveals: /vault/other.dat      # chain: on unlock, reveals another file's key
# --- surveillance / recon (needs a `tracer` block on the theme/scenario) ---
tracer: true                   # this file arms the tracer on intrusion
tracerSeconds: 25              # per-file overrides (win over theme defaults):
tracerPenalty: 8               #   window · seconds lost per failed roll ·
tracerStartAfter: 0            #   failed attempts before arming ·
tracerNocrackSeconds: 3        #   fast trace when brute-forcing a hardened file
checkDC: 12                    # makes `check` a scan roll (one per file)
checkMisleadsOnFail: true      # a badly-failed scan returns a FALSE reading
---
Content revealed after unlocking.
```

The surveillance/recon keys are detailed in
[Cinematics → Tracer](Cinematics#tracer-tracer) and
[Recon scan](Cinematics#recon-scan-check-checkdc).

### `crack` vs `decrypt`

- **`decrypt <file> [key]`** — opens by **password**. Omit the key and a masked dialog appears. The progress bar runs in its own popup over the dialog.
- **`crack <file>`** — **brute force**. If `crackable: false`, crack is refused (`crackFailMessage`) and only `decrypt` works.

### Difficulty check (`crackDC`)

If a file has `crackDC`, `crack` opens a dialog asking for the **player's roll**
(a number):

- Roll **greater** than the DC → the crack runs.
- Otherwise it **fails** and spends one of `crackAttempts` (default 3).
- Once attempts run out the file is in **lockout** — only the password (`decrypt`) opens it.

The DC is hidden from players (visible only in GM mode). A roll-checked crack is
also what arms the [tracer](Cinematics#tracer-tracer), if the theme/scenario
defines one.

### Coercion & chains

- Front-matter values coerce to boolean/number automatically; **quote** a value to force a string (e.g. a numeric password `password: "12345"`).
- **`reveals`** accepts multiple comma-separated paths. On unlock, each named file's password becomes known (chain unlocks).

### Persistence

Unlocks persist per scenario (saved to `localStorage`); the `reset` command wipes
them, as does a `reboot` or theme switch for the session view. `ls` marks locked
files with `[LOCKED]`.

---

## Português

- **Arquivo aberto** = só o texto. Crie `files/nota.md` com o conteúdo.
- **Arquivo trancado** = bloco de front-matter (`---`) no topo + conteúdo:

```
---
locked: true
password: swordfish            # habilita decrypt
crackable: true                # false = só decrypt
crackTime: 8000                # ms (override por arquivo)
decryptTime: 1500
lockLabel: BYPASSING ICE       # label da barra de crack
decryptLabel: RESOLVING KEY
crackSuccessMessage: ACCESS GRANTED.
crackFailMessage: encryption too strong   # se crackable=false
crackDC: 12                    # teste de dificuldade: crack abre um diálogo pedindo a rolagem
crackAttempts: 3               # vidas antes do lockout (padrão 3)
reveals: /cofre/outro.dat      # cadeia: ao destrancar, revela a senha de outro arquivo
# --- vigilância / recon (precisa de um bloco `tracer` no tema/cenário) ---
tracer: true                   # este arquivo arma o tracer ao ser invadido
tracerSeconds: 25              # overrides por arquivo (têm prioridade):
tracerPenalty: 8               #   janela · segundos perdidos por rolagem falha ·
tracerStartAfter: 0            #   falhas antes de armar ·
tracerNocrackSeconds: 3        #   trace rápido ao forçar arquivo blindado
checkDC: 12                    # torna o `check` uma rolagem (uma por arquivo)
checkMisleadsOnFail: true      # falha grave devolve uma leitura FALSA
---
Conteúdo revelado após o desbloqueio.
```

As chaves de vigilância/recon estão detalhadas em
[Cinematografia → Rastreador](Cinematics#rastreador-tracer) e
[Scan de recon](Cinematics#recon-scan-check-checkdc).

### `crack` vs `decrypt`

- **`decrypt <file> [key]`** — abre por **senha**. Sem a key, abre um diálogo mascarado. A barra de progresso roda no próprio popup sobre o diálogo.
- **`crack <file>`** — **força bruta**. Se `crackable: false`, o crack é recusado (`crackFailMessage`) e só o `decrypt` funciona.

### Teste de dificuldade (`crackDC`)

Se um arquivo tem `crackDC`, o `crack` abre um diálogo pedindo o resultado da
**rolagem do jogador** (um número):

- Rolagem **maior** que o DC → o crack roda.
- Senão, **falha** e gasta uma das `crackAttempts` (padrão 3).
- Esgotadas as tentativas, o arquivo fica em **lockout** — só abre com a senha (`decrypt`).

O DC fica oculto pros jogadores (visível só no Modo Mestre). Um crack com teste
de rolagem é também o que arma o [rastreador](Cinematics#rastreador-tracer), se
o tema/cenário definir um.

### Coerção & cadeias

- Valores do front-matter coagem pra boolean/número automaticamente; use **aspas** pra forçar string (ex.: senha numérica `password: "12345"`).
- **`reveals`** aceita vários paths separados por vírgula. Ao destrancar, a senha de cada arquivo nomeado passa a ser conhecida (cadeia de desbloqueios).

### Persistência

Desbloqueios duram por cenário (salvos no `localStorage`); o comando `reset`
apaga, assim como `reboot` ou troca de tema para a visão da sessão. `ls` marca
arquivos trancados com `[LOCKED]`.
