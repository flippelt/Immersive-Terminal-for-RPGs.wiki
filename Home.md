# Immersive Terminal for RPGs — Wiki

🇧🇷 [Português](#português) · 🇬🇧 [English](#english)

This wiki documents the **specific functions** of the project: every command,
how to author themes and scenarios, locked files, and the cinematic effects
(events, self-destruct, tracer). The [README](https://github.com/flippelt/Immersive-Terminal-for-RPGs)
stays short — the detail lives here.

![Heimdall (NetWatch) after boot — MOTD and prompt](images/scenario-motd.png)

![`cat case.md` opens the CRT file viewer](images/scenario-load.png)

> 🛠 **Companion editor (web):** build scenarios visually (no hand-edited JSON) with
> **[scenario-forge](https://flippelt.github.io/scenario-forge/)** — file tree,
> flags, dialog and events by form, with a live in-process preview. Same engine
> as this terminal (`rpgterm-engine`).

---

## English

### Pages

- **[Commands](Commands)** — every built-in command, keyboard shortcuts, GM mode, loading a campaign from the URL.
- **[Authoring: Themes](Authoring-Themes)** — the theme skin JSON (palette, font, CRT, sounds, banner, boot).
- **[Authoring: Scenarios](Authoring-Scenarios)** — the scenario folder, `scenario.json`, the `files/` tree, markdown, login, dialog (`query`), images.
- **[Custom Scenarios](Custom-Scenarios)** — load a campaign from a URL or pasted JSON, no repo edit.
- **[Locked Files](Locked-Files)** — front-matter reference, `crack` vs `decrypt`, difficulty rolls (`crackDC`), unlock chains (`reveals`).
- **[Cinematics](Cinematics)** — unlock events, countdowns, self-destruct popup, the Cyberpunk tracer.
- **[Architecture](Architecture)** — host vs `rpgterm-engine`, schema, source layout, fonts.

### Quick start

```bash
npm install
npm run dev      # http://localhost:5173
```

See the [README](https://github.com/flippelt/Immersive-Terminal-for-RPGs) for build/deploy and the feature overview.

---

## Português

> 🛠 **Editor companheiro (web):** monte cenários visualmente (sem editar JSON) em
> **[scenario-forge](https://flippelt.github.io/scenario-forge/)** — árvore de
> arquivos, flags, diálogo e eventos por formulário, com preview in-process.
> Mesmo motor deste terminal (`rpgterm-engine`).

![Heimdall (NetWatch) depois do boot — MOTD e prompt](images/scenario-motd.png)

![`cat case.md` abre o visualizador CRT](images/scenario-load.png)

### Páginas

- **[Comandos](Commands)** — todos os comandos built-in, atalhos de teclado, Modo Mestre, carregar campanha pela URL.
- **[Autoria: Temas](Authoring-Themes)** — o JSON da skin do tema (paleta, fonte, CRT, sons, banner, boot).
- **[Autoria: Cenários](Authoring-Scenarios)** — a pasta do cenário, `scenario.json`, a árvore `files/`, markdown, login, dialog (`query`), imagens.
- **[Cenários Custom](Custom-Scenarios)** — carregar uma campanha de uma URL ou JSON colado, sem editar o repo.
- **[Arquivos Trancados](Locked-Files)** — referência do front-matter, `crack` vs `decrypt`, teste de dificuldade (`crackDC`), cadeias (`reveals`).
- **[Cinematografia](Cinematics)** — eventos ao destrancar, contagens regressivas, popup de autodestruição, o rastreador do Cyberpunk.
- **[Arquitetura](Architecture)** — host vs `rpgterm-engine`, schema, layout do código, fontes.

### Início rápido

```bash
npm install
npm run dev      # http://localhost:5173
```

Veja o [README](https://github.com/flippelt/Immersive-Terminal-for-RPGs) para build/deploy e a visão geral dos recursos.
