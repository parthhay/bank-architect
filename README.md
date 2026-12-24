# Bank Architect

**[🚀 Launch Bank Architect](https://parthhay.github.io/bank-architect/)**

Plan a new Old School RuneScape bank layout without moving a single item in the game.

## Use Online

Open the [hosted planner](https://parthhay.github.io/bank-architect/) in your browser. No sign-in or installation is required. Your bank data stays on your device.

**Try Demo Bank** loads 128 sample items across six intentionally messy tabs. Drag the shark onto Food, switch to Insert and experiment. Undo edits or reset the demo whenever you like. No plugins are needed to try it.

## Use Offline

Choose **Download Offline HTML** on the [welcome screen](https://parthhay.github.io/bank-architect/) or open [index.html](index.html) on GitHub and click **Download raw file**. Open the saved file in a desktop browser. You can now use it without an internet connection.

The HTML includes all scripts, styles, fonts and sample icons. The hosted version needs an initial page request. The planner makes no OSRS Wiki API calls or external item lookups. It has no analytics, and the page sets `connect-src 'none'`. Links to plugins and credits only open when you choose them.

## Import a real bank

Use **both** of these RuneLite Plugin Hub plugins for a complete import. Open the same bank for both steps. Clear searches, close tag views and avoid moving items between captures.

1. [Bank Screenshot](https://runelite.net/plugin-hub/show/bank-screenshot) — Set **Display** to **Frame**, turn **Use Resource Pack** off and enable **Copy to Clipboard**. Click the screenshot button in your bank. Paste into Bank Architect with **Ctrl+V** before copying anything else. You can also choose the original PNG.
2. [Bank Memory](https://runelite.net/plugin-hub/show/bank-memory) — Open **Saved banks**, right-click the bank that matches your screenshot and choose **Copy item data to clipboard**. Paste it into the second field with **Ctrl+V**.
3. Select **Build My Bank**. Check the first and last items in each tab. Use **Review Zeros** to label placeholders missing from the item export.

The scanner expects the original 488-pixel-wide, eight-column full-bank PNG with the standard brown background. A regular screenshot, cropped image or different theme can break alignment. If counts disagree, recapture both inputs and check the settings. Matching counts alone cannot detect every ordering difference. An image alone gives an icon-only layout. Text alone gives a flat list.

## Customize the planner

Choose from seven themes in **Style**. New visitors start with **Wiki Light**. The other options are **Wiki Dark**, **Wiki Dark Brown**, **Forest**, **Plum**, **Sea Mist** and **Classic OSRS**. Your browser remembers your selection when local storage is available.

Switch between **In-Game Bank** and **Item Boxes**, or use **Grid Size** for 1× or 2× icons. These settings only change the planner display. Keep the standard RuneLite bank theme when taking the screenshot.

## Plan and save

- Drag an item to another slot, or click two slots. **Swap** exchanges them. **Insert** shifts the items between them.
- Drag onto a tab name to move items across tabs. Rename or reorder tabs, keeping ∞ first.
- Use **Bank Filler** for a spacer and **Custom Placeholder** for a future item.
- Choose **Save Plan** to download a JSON file containing the layout, quantities and cropped icons. Use **Open Plan** to resume. Save before closing or refreshing.

Your bank stays in the browser. Only style and layout preferences use local storage. Keep saved plans private if you do not want to share their contents. The planner does not connect to RuneLite, operate the game or provide in-game sorting instructions.

## About and credits

Developed with AI assistance. Independent community project, unaffiliated with Jagex, RuneLite or the OSRS Wiki. The demo uses hand-picked items and fictional quantities, with no player bank export or screenshot.

- Old School RuneScape artwork belongs to Jagex Ltd. Demo sprites and Bank filler icon sourced from [OSRSBox](https://github.com/osrsbox/osrsbox-db).
- [RuneScape Chat ’07](https://fontstruct.com/fontstructions/show/855573) by WolfieMario, embedded unmodified from RuneLite under Creative Commons Attribution–NonCommercial–ShareAlike.
- Wiki theme colors adapted from the [OSRS Wiki](https://oldschool.runescape.wiki/). No live dependency.

## License

The original Bank Architect code is available under the [MIT License](LICENSE). That license does not cover the third-party material embedded in `index.html`: the Old School RuneScape artwork, which belongs to Jagex Ltd, and the RuneScape Chat ’07 font, which keeps its own Creative Commons Attribution–NonCommercial–ShareAlike license. If you reuse the project, follow their terms or remove them.
