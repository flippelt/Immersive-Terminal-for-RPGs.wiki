# Cinematics · Cinematografia

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

Three GM-authored cinematic effects: **unlock events**, the **self-destruct
popup**, and the **tracer**. All are optional and defined in `scenario.json`
(or the theme skin).

---

## English

### Unlock events (`events`)

In `scenario.json`, map a path to a list of lines that play when that file is
unlocked (crack or decrypt). Lines can be any type — text, `progress`,
`countdown`.

```jsonc
"events": {
  "/blackbox.dat": [
    { "text": ">>> TRACE INITIATED", "type": "err" },
    { "type": "countdown", "from": 5, "interval": 700, "label": "TRACE IN", "alarm": true },
    { "text": ">>> you are flagged.", "type": "err" }
  ]
}
```

A `countdown` line ticks from `from` to zero every `interval` ms; `alarm: true`
gives it the pulsing alert styling.

### Self-destruct (`selfDestruct`)

The `selfdestruct` command (alias `destruct`) opens a **large popup** with a
ticking countdown and an **OVERRIDE** area — typing the GM-defined code aborts;
reaching zero detonates.

```jsonc
"selfDestruct": {
  "from": 10, "interval": 800,
  "override": "OVERRIDE-937",        // GM code to abort
  "armed": "EMERGENCY DESTRUCT SYSTEM ARMED",
  "aborted": ["destruct sequence aborted."],  // lines after aborting
  "detonate": ["DETONATION."]        // lines on detonation
}
```

### Tracer (`tracer`) {#tracer-tracer}

Cyberpunk-style. When the player starts a roll-checked `crack` (a file with
`crackDC` — see [Locked Files](Locked-Files)), a popup opens in the **top-right
corner** with a silent countdown — just to show they're being traced. Each
**failed roll** drags the tracer **earlier**. Time and penalty are set by the GM
(in `scenario.json` or the theme skin).

```jsonc
"tracer": {
  "seconds": 30,                          // total countdown time
  "penalty": 7,                           // seconds removed per failed roll
  "label": "ICE TRACE",                   // counter prefix
  "active": "ICE TRACE ACTIVE",           // title while tracing
  "complete": "TRACE COMPLETE — LOCATION FIXED"  // title at zero
}
```

The tracer is silent by design (no beep). It starts once per session on the
first roll-checked crack and persists until reboot/theme switch.

---

## Português

### Eventos ao destrancar (`events`)

No `scenario.json`, mapeie um path pra uma lista de linhas que tocam quando
aquele arquivo é destrancado (crack ou decrypt). Pode incluir qualquer tipo de
linha — texto, `progress`, `countdown`.

```jsonc
"events": {
  "/blackbox.dat": [
    { "text": ">>> TRACE INITIATED", "type": "err" },
    { "type": "countdown", "from": 5, "interval": 700, "label": "TRACE IN", "alarm": true },
    { "text": ">>> you are flagged.", "type": "err" }
  ]
}
```

Uma linha `countdown` conta de `from` até zero a cada `interval` ms; `alarm: true`
dá o estilo de alerta pulsante.

### Autodestruição (`selfDestruct`)

O comando `selfdestruct` (alias `destruct`) abre um **popup grande** com contagem
regressiva e uma área **OVERRIDE** — digitar o código (definido pelo Mestre)
aborta; chegar a zero detona.

```jsonc
"selfDestruct": {
  "from": 10, "interval": 800,
  "override": "OVERRIDE-937",        // código do Mestre pra abortar
  "armed": "EMERGENCY DESTRUCT SYSTEM ARMED",
  "aborted": ["destruct sequence aborted."],  // linhas após abortar
  "detonate": ["DETONATION."]        // linhas ao detonar
}
```

### Rastreador (`tracer`) {#rastreador-tracer}

Estilo Cyberpunk. Quando o jogador inicia um `crack` com teste de rolagem
(arquivo com `crackDC` — veja [Arquivos Trancados](Locked-Files)), abre um popup
no **canto superior direito** com uma contagem regressiva silenciosa — só pra
mostrar que ele está sendo rastreado. Cada **rolagem falha** **adianta** o
rastreador. Tempo e punição são definidos pelo Mestre (no `scenario.json` ou no
skin do tema).

```jsonc
"tracer": {
  "seconds": 30,                          // tempo total da contagem
  "penalty": 7,                           // segundos removidos por erro
  "label": "ICE TRACE",                   // prefixo do contador
  "active": "ICE TRACE ACTIVE",           // título enquanto rastreia
  "complete": "TRACE COMPLETE — LOCATION FIXED"  // título ao zerar
}
```

O rastreador é silencioso por design (sem beep). Inicia uma vez por sessão no
primeiro crack com teste de rolagem e dura até reboot/troca de tema.
