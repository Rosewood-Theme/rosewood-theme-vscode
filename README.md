# Rosewood Theme

*A color theme built on one semantic role structure for syntax highlighting, with touches of woodsmoke, fireside amber, and spruce shadow.*

Six variants in one family — three dark, three light — all sharing the same sparse, legible accent structure: function names, classes, and constants pop; variables read as plain text; keywords and punctuation recede.

## Variants

**Rosewood**
![Rosewood variant](screenshots/rosewood.png)

**Spruce**
![Spruce variant](screenshots/spruce.png)

**Mahogany**
![Mahogany variant](screenshots/mahogany.png)

**Aspen**
![Aspen variant](screenshots/aspen.png)

**Birch**
![Birch variant](screenshots/birch.png)

**Maple**
![Maple variant](screenshots/maple.png)

## Install

1. Open the Extensions view in VS Code (`Cmd+Shift+X` / `Ctrl+Shift+X`).
2. Search for **Rosewood Theme** and install it.
3. Open `Preferences: Color Theme` (`Cmd+K Cmd+T` / `Ctrl+K Ctrl+T`) and pick a variant.

## Why this theme looks the way it does

The design rationale, the full 14-role color structure, and a guide for porting this palette to another editor all live in the [head repo](https://github.com/Rosewood-Theme/rosewood-theme) — this repo is just the VS Code build of it.

## Developing

The theme JSON in `themes/*-color-theme.json` is generated, not hand-edited — the palette (`pinecone.config.js`) and the build/watch commands live in the [head repo](https://github.com/Rosewood-Theme/rosewood-theme), which writes its output here. To regenerate, clone that repo as a sibling directory and follow its "Generating a theme" instructions, pointed at this repo's `themes/` folder.

```sh
npm install
npm run preview  # serve the live preview tool at localhost:5500/preview/
```

Press F5 to launch an Extension Development Host with the current build loaded.

## License

MIT — see [LICENSE](LICENSE).
