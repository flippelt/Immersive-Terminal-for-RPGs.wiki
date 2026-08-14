# Architecture · Arquitetura

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

---

## English

### Source layout

```
src/
  App.jsx                  theme/scenario state, GM mode, CSS vars, URL params, idle
  audio/sfx.js             Web Audio synthesis (keystroke/beep/whoosh/hum)
  styles/{base,crt}.css    @font-face fonts + CRT effect
  components/
    Terminal.jsx           history, typewriter queue, command ctx (host smoke-tested)
    Prompt.jsx             input with inline cursor
    OutputLine.jsx         line (typewriter / banner / progress / countdown)
    ProgressModal.jsx      popup with the animated bar (crack/decrypt)
    SelfDestructModal.jsx  big self-destruct popup + OVERRIDE
    Tracer.jsx             top-right tracer countdown popup
    CountdownLine.jsx      self-destruct / event countdown
    InputModal.jsx         password / roll dialog
    Screensaver.jsx        idle animation
    ThemeSwitcher.jsx · AudioToggle.jsx
  themes/
    index.js                       disk loader only (import.meta.glob)
    scenarios/<theme>/<id>/
      scenario.json                motd + commands + login + events + selfDestruct + tracer
      files/**                     terminal files (text / front-matter)
public/fonts/              self-hosted fonts (.ttf/.otf)
```

Logic that used to live here — VFS, command parser, crack/tracer/decrypt,
markdown, **skins**, **composeTheme / composeCustomScenario**, **JSON Schema** —
is in [`rpgterm-engine`](https://www.npmjs.com/package/rpgterm-engine). This
repo is the reference host + demo fixtures. The **[scenario-forge](https://github.com/flippelt/scenario-forge)**
editor consumes the same package.

### How it fits together

- **`src/themes/index.js`** globs `scenarios/*/*/files/**` and calls
  `composeTheme(themeId, loadedScenario, lang)` from the engine. It does not
  reimplement front-matter, i18n or the skin merge.
- **Schema** (`rpgterm-engine/schema` and `rpgterm-engine/schema/frontmatter`)
  is the contract. CI in this repo validates every demo `scenario.json` and
  every file's front-matter against it. `composeCustomScenario` validates a
  pasted/shared bundle before composing.
- The **[scenario-forge](https://github.com/flippelt/scenario-forge)** editor
  can push a bundle here live via `postMessage` (`rpgterm:load`) or
  `?scenario64=` for preview.
- No backend, no client-side router — the theme/scenario are chosen via URL
  query params (`?theme=…&scenario=…`).
- Skins are **not** added in this repo. Open a PR on `rpgterm-engine`
  (`src/themes/<id>.json`).

### Offline / PWA

The app installs and runs offline. A service worker (`public/sw.js`,
cache-first with a background refresh) caches the shell, code, fonts and
scenarios after one online visit; the web manifest (`public/manifest.webmanifest`,
relative paths) makes it installable under both the Pages subpath and the
domain root. Registered in production only, scoped to `import.meta.env.BASE_URL`.
Handy for running the prop at a table with no/flaky wifi.

### Fonts

Self-hosted in [`public/fonts/`](https://github.com/flippelt/Immersive-Terminal-for-RPGs/tree/main/public/fonts) — no external calls.

- **3270 Nerd Font** — BSD-2-Clause (3270) + MIT (Nerd Font).
- **Terminal Grotesque** (Raphaël Bastide) — SIL Open Font License.

---

## Português

### Layout do código-fonte

```
src/
  App.jsx                  estado de tema/cenário, GM mode, CSS vars, URL params, idle
  audio/sfx.js             síntese Web Audio (keystroke/beep/whoosh/hum)
  styles/{base,crt}.css    fontes @font-face + efeito CRT
  components/
    Terminal.jsx           histórico, fila de typewriter, ctx dos comandos
    Prompt.jsx             input com cursor inline
    OutputLine.jsx         linha (typewriter / banner / progress / countdown)
    ProgressModal.jsx      popup com a barra animada (crack/decrypt)
    SelfDestructModal.jsx  popup grande de autodestruição + OVERRIDE
    Tracer.jsx             popup do rastreador no canto superior direito
    CountdownLine.jsx      contagem de autodestruição / evento
    InputModal.jsx         diálogo de senha / rolagem
    Screensaver.jsx        animação ociosa
    ThemeSwitcher.jsx · AudioToggle.jsx
  themes/
    index.js                       só o loader de disco (import.meta.glob)
    scenarios/<tema>/<id>/
      scenario.json                motd + commands + login + events + selfDestruct + tracer
      files/**                     arquivos do terminal (texto / front-matter)
public/fonts/              fontes self-hosted (.ttf/.otf)
```

A lógica que morava aqui — VFS, parser de comandos, crack/tracer/decrypt,
markdown, **skins**, **composeTheme / composeCustomScenario**, **JSON Schema** —
está no [`rpgterm-engine`](https://www.npmjs.com/package/rpgterm-engine). Este
repo é o host de referência + fixtures de demo. O editor
**[scenario-forge](https://github.com/flippelt/scenario-forge)** consome o mesmo
pacote.

### Como se encaixa

- **`src/themes/index.js`** faz glob de `scenarios/*/*/files/**` e chama
  `composeTheme(themeId, loadedScenario, lang)` do engine. Não reimplementa
  front-matter, i18n nem o merge da skin.
- O **schema** (`rpgterm-engine/schema` e `rpgterm-engine/schema/frontmatter`)
  é o contrato. O CI deste repo valida cada `scenario.json` de demo e o
  front-matter de cada arquivo. `composeCustomScenario` valida um bundle
  colado/compartilhado antes de montar.
- O editor **[scenario-forge](https://github.com/flippelt/scenario-forge)**
  consegue enviar um bundle pra cá ao vivo via `postMessage` (`rpgterm:load`)
  ou `?scenario64=` pra preview.
- Sem backend, sem router no cliente — tema/cenário são escolhidos por query
  params na URL (`?theme=…&scenario=…`).
- Skins **não** se adicionam neste repo. Abra um PR no `rpgterm-engine`
  (`src/themes/<id>.json`).

### Offline / PWA

O app instala e roda offline. Um service worker (`public/sw.js`, cache-first com
refresh em background) guarda o shell, código, fontes e cenários após uma visita
online; o web manifest (`public/manifest.webmanifest`, paths relativos) o torna
instalável tanto no subpath do Pages quanto na raiz do domínio. Registrado só em
produção, com escopo em `import.meta.env.BASE_URL`. Útil pra rodar o prop numa
mesa com wifi ruim ou sem internet.

### Fontes

Self-hosted em [`public/fonts/`](https://github.com/flippelt/Immersive-Terminal-for-RPGs/tree/main/public/fonts) — sem chamadas externas.

- **3270 Nerd Font** — BSD-2-Clause (3270) + MIT (Nerd Font).
- **Terminal Grotesque** (Raphaël Bastide) — SIL Open Font License.
