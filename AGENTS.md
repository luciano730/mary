# Instructions for coding agents

This repo holds the website and tools of Mary Criativa, a small studio that makes digital invitations. The owner speaks Portuguese (Brazil). All user-facing text in the apps is in Portuguese, so keep new UI text in Portuguese.

## Folders

- `mary-criativa/index.html`: shop-style website (HTML, CSS and JS in one file).
- `mary-criativa/convites/`: dark invitation catalog page.
- `mary-criativa/catalogo/`, `mary-criativa/posts/`: brand catalog (PDF) and Canva post templates.
- `mary-criativa/estudio/`: **Estúdio de Convites**, the invitation builder app. Most work happens here.
- Root `index.html` and `img/`: older site files, do not change unless asked.

## Estúdio de Convites: hard rules

1. **No build step.** Plain HTML, CSS and vanilla JavaScript. No React, no bundler, no npm dependencies, no TypeScript. It is served as static files on GitHub Pages. The only external script is JSZip 3.10.1 from cdnjs.
2. **Do not break the data format.** Projects live in IndexedDB (database `mary-estudio-convites`, stores `projetos`, `midias`, `config`). All reads and writes go through `js/store.js`. If you add a field, give it a default in `novoProjeto` and in `completar`, so old projects still open. Never rename or remove existing fields.
3. **Keep the export working.** `js/exportar.js` builds a `.zip` by fetching `convite.html`, `css/convite.css`, `js/store.js` and `js/convite.js` and inlining them. Any new file the invitation needs must be added there too, and the invitation must keep working when opened from that zip (offline, relative paths, no server).
4. **Editor and preview talk through `postMessage`** (same origin check). Editor to preview: `projeto`, `tela`, `posicionar`, `selecionar`, `video-ir`, `pagina`. Preview to editor: `previa-pronta`, `tela-atual`, `posicao`, `selecionar`, `pagina-atual`. Keep these names.
5. **Buttons are positioned in % of the "palco"** (the stage sized to the media aspect ratio). Keep that, so buttons stay on top of the art on any screen size.
6. **Mobile first.** The editor must work at 390px wide with no horizontal scroll. The invitation is opened on phones from WhatsApp links (iOS Safari and Android Chrome).
7. Palette: dark warm background `#0E0B0C`, off-white `#F4E6E2`, rose `#E8B8B1`, champagne `#D9C09A`, font Jost. Do not go back to purple.
8. Guest-facing invitation text supports pt, en and es (`TEXTOS` in `store.js`). Add all three when you add a string.

## Files in `mary-criativa/estudio/`

- `index.html` + `js/painel.js`: dashboard (projects, status, brand settings).
- `editor.html` + `js/editor.js`: editor with live phone preview.
- `convite.html` + `js/convite.js` + `css/convite.css`: the invitation the guest sees. One engine for all types (cinematografico, interativo, livrinho, revelacao, quebracabeca, presentes).
- `js/store.js`: data layer and shared definitions (types, buttons, texts, icons).
- `js/exportar.js`: zip export. `js/ui.js`: toast and dialogs.
- `css/app.css`: dashboard and editor styles.

## How to check your change

There is no automated test suite in the repo. Serve the folder and test by hand:

```
cd mary-criativa/estudio && python3 -m http.server 8765
```

Then open http://localhost:8765/ and check: create a project of the type you touched, upload media, move a button in "Posicionar botões", open the invitation, and export the zip and open its `index.html`. Check at a phone width (390px) too.

## Working style

- Small, focused changes. Do not reformat or rewrite files you are not changing.
- Do not commit secrets or personal data.
- Update `mary-criativa/README.md` (in Portuguese) when you change how something works for the user.
