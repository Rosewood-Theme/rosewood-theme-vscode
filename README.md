<p align="center">
  <img src="images/rosewood-theme-icon.png" width="80" />
  <h2 align="center">Rosewood Theme</h2>
</p>

<p align="center">A color theme built on one semantic role structure for syntax highlighting, with touches of woodsmoke, fireside amber, and spruce shadow.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=rosewood-theme.rosewood-theme">Marketplace</a>
  ·
  <a href="#variants">Variants</a>
  ·
  <a href="#install">Install</a>
  ·
  <a href="https://github.com/Rosewood-Theme/rosewood-theme">Head Repo</a>
</p>

This theme uses **sparse strong color to highlight what is actually meaningful**:
- function definitions, function calls, class names, and constants are highlighted;
- variables, attributes, and parameters are neutral (the equivalent of plain text);
- code keywords, code "punctuation," and comments recede visually.

Visit our [theme repo](https://github.com/Rosewood-Theme/rosewood-theme) to read more about the rationale behind this color theme, the full semantic color role structure, and a guide for porting this palette to another editor.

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
