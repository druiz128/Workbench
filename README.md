# Workbench 2.0 — Native UI & Fonts


**[Download Workbench 2.0 (NUI + Fonts)](https://github.com/druiz128/Workbench/raw/main/Workbench%202.0/Workbench_2.0.zip)** · Author: **Starx** · Windower command: `//wb`

Workbench combines crafting, skill-up planning, inventory management and desynthesis in one resizable interface.

- Search and filter 4,246 synthesis recipes by craft, level, availability or favorites.
- Browse 267 desynthesis routes, compare crystal requirements and potential returns, and select the desired route.
- Plan crafting queues, combine material shortages into a shopping list and recover materials from supported storage bags.
- Manage guild ranks, food and support, auto-sell, auto-drop and auto-desynth from the interface.
- Six color themes, opaque dropdowns, keyboard-friendly search and a back button.

### Native UI and typography

- Native NUI window frames, item icons and gauges, following the FFXI window style.
- Five font options in Settings: FFXI Native, Source Sans 3 (default), Roboto, Atkinson Hyperlegible and Cascadia Mono.
- Custom font size adjustment from 85% to 120%, independent of window scaling.
- Font preferences saved per character; no additional font installation needed.
- Switch between NUI and the original Legacy renderer in Settings or using `//wb renderer nui` / `//wb renderer legacy`.

![Comparison of the four bundled custom fonts](previews/fonts.png)

*Font samples rendered from the bundled glyph textures; not an in-game screenshot.*

### Interface previews

*Original Legacy interface previews, retained for reference with illustrative inventory and queue data; not live gameplay screenshots.*

| Crafting and materials | Desynthesis catalog |
| :---: | :---: |
| ![Crafting screen with ingredient icons and shortfalls](previews/bench.png) | ![Desynthesis catalog with two crystal routes for Yagudo Necklace](previews/desynth-preview.png) |

| Craft dropdown and recipe search | Queue and shopping list |
| :---: | :---: |
| ![Opaque craft selection dropdown with filtered recipe browser](previews/dropdown.png) | ![Crafting queue and combined material shopping list](previews/planner.png) |

<details>
<summary>Midnight Teal theme preview</summary>

![Workbench in the Midnight Teal color theme](previews/teal.png)

</details>

### Installation

1. If upgrading, unload Workbench with `//lua unload Workbench` and back up its existing folder, including your character settings in `data`.
2. Extract the ZIP into your Windower `addons` directory, preserving the `Workbench` folder.
3. Load the addon using `//lua load Workbench`.
4. Use `//wb` to open the interface. See the included `README.txt` for commands, settings and safety notes.

The native renderer has been tested in-game by the author. The new font options and existing crafting/UI behavior passed offline regression tests; live font rendering may vary with client scaling. The native DLL is bundled, and Legacy rendering remains available as a fallback. Review auto-sell, auto-drop and auto-desynth settings before starting.


### Release integrity and credits

SHA-256: `df605cab29829af0b188e96efdd128faa5679649e3299c936bdf5303f943d4c1`



Native renderer: [jintawk/nui](https://github.com/jintawk/nui). Third-party notices and font attributions are included in the ZIP's README.txt.
