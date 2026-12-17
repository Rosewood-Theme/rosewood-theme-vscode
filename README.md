# Rosewood Theme

*A color theme built on one semantic role structure for syntax highlighting, with touches of woodsmoke, fireside amber, and spruce shadow.*

This theme uses **sparse strong color to highlight what is actually meaningful**:
- function definitions, function calls, class names, and constants are highlighted;
- variables, attributes, and parameters are white-ish (the equivalent of plain text);
- code keywords, code "punctuation," and comments recede visually.

In particular, major consideration was given to **grouping "like" syntax together into color families**:
- `function` family (bright) — function names and calls; also the primary UI accent
- `class` family (bright) — class/type names; also the secondary UI accent
- `keyword` family (muted) — language keywords and code "punctuation"
- `constant` family (muted) — numbers, strings, booleans, enum values
- `variable` family (neutral) - variables, attributes, and parameters
- `comments` family (neutral) - comments and line numbers; also the UI background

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

This repo holds only what the packaged extension needs — the generated theme JSON, the extension manifest, and packaging config. The palette (`pinecone.config.js`), the build/watch commands, and the live preview tool all live in the [head repo](https://github.com/Rosewood-Theme/rosewood-theme), which writes its generated output into this repo's `themes/` folder (expects this repo checked out as a sibling directory). See that repo's README for how to regenerate or preview.

Press F5 to launch an Extension Development Host with the current build loaded.

## License

MIT — see [LICENSE](LICENSE).
