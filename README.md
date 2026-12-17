<p align="center">
  <img src="images/rosewood-theme-icon.png" width="80" />
  <h2 align="center">Rosewood Theme</h2>
</p>

<p align="center">
  <a href="https://rosewoodtheme.com/" style="margin-right:12px"><img src="images/chips/website.png" width="78" height="22" /></a><a href="#variants" style="margin-right:12px"><img src="images/chips/variants.png" width="86" height="22" /></a><a href="#install"><img src="images/chips/install.png" width="78" height="22" /></a>
</p>

<p align="center"><em>A color theme built on one semantic role structure for syntax highlighting, with touches of woodsmoke, fireside amber, and spruce shadow.</em></p>

A family of 6 original color palettes — three dark (Rosewood, Spruce, Mahogany), three light (Aspen, Birch, Maple) — all mapped onto one shared semantic color role structure, so every variant is built the same way and reasons about contrast and emphasis the same way.

This theme uses **sparse strong color to highlight what is actually meaningful**:
- function definitions, function calls, class names, and constants are highlighted;
- variables, attributes, and parameters are neutral (the equivalent of plain text);
- code keywords, code "punctuation," and comments recede visually.

Visit our [website](https://rosewoodtheme.com/) to read more about the rationale behind this color theme, the full semantic color role structure, and a guide for porting this palette to another editor.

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

## Developing

This repo holds only what the packaged extension needs — the generated theme JSON, the extension manifest, and packaging config. The palette (`pinecone.config.js`), the build/watch commands, and the live preview tool all live in the [head repo](https://github.com/Rosewood-Theme/rosewood-theme), which writes its generated output into this repo's `themes/` folder (expects this repo checked out as a sibling directory). See that repo's README for how to regenerate or preview.

Press F5 to launch an Extension Development Host with the current build loaded.

## License

MIT — see [LICENSE](LICENSE).
