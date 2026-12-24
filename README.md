# Bank Architect

**[🚀 Launch Bank Architect](https://parthhay.github.io/bank-architect/)**

Plan your Old School RuneScape bank layout in your browser before you move anything in game.

## Getting started

Open the [planner](https://parthhay.github.io/bank-architect/) and click **Try Demo Bank** to play around with a messy sample bank, or import your own. There's nothing to install and no account to make.

To use it offline, click **Download Offline HTML** on the welcome screen and open the saved file in your browser.

## Import your bank

You'll need two RuneLite plugins: [Bank Screenshot](https://runelite.net/plugin-hub/show/bank-screenshot) for your layout and icons, and [Bank Memory](https://runelite.net/plugin-hub/show/bank-memory) for item names and quantities. Don't change your bank between steps, or the two won't match.

1. **Set up Bank Screenshot.** In the plugin settings, set **Display** to **Frame**, turn off **Use Resource Pack** and turn on **Copy to Clipboard**.
2. **Take the screenshot.** Open your bank with all tabs showing and no search active, then click the plugin's screenshot button. In Bank Architect, press **Ctrl+V** to paste it.
3. **Copy your item data.** In Bank Memory, open **Saved banks**, right-click your bank and choose **Copy item data to clipboard**. Paste it into the second field.
4. **Click Build My Bank.** Check that the first and last items in each tab look right.

Bank Memory doesn't export in-game placeholders, so those come in without names. You can name them with **Name Placeholders**.

If something doesn't line up, take both captures again. The planner needs the plugin's original image (488 pixels wide) with the standard brown bank theme, so regular screenshots, cropped images and other bank themes won't work.

## Plan your layout

- **Move items** by dragging them, or by clicking an item and then a slot. **Swap** trades two items, and **Insert** shifts the others over to make room.
- **Change tabs** by dragging an item onto a tab name. You can rename and reorder tabs too, but ∞ always stays first.
- **Save a spot** with **Bank Filler** for a blank space, or **Custom Placeholder** for an item you don't have yet.
- **Change the look** with seven themes, two layouts and larger icons.
- **Save your plan** before you close or refresh the page. **Save Plan** downloads it as a file, and **Open Plan** loads it again.

## Privacy

Your bank data stays on your device. The planner has no analytics, makes no outside requests after it loads and doesn't connect to RuneLite or your game. Saved plans include your items and quantities, so keep that in mind before sharing one.

## Credits

This is a fan project built with AI assistance. It isn't affiliated with Jagex, RuneLite or the OSRS Wiki.

- Old School RuneScape artwork belongs to Jagex Ltd. The demo sprites and Bank Filler icon come from [OSRSBox](https://github.com/osrsbox/osrsbox-db).
- The Classic OSRS theme uses [RuneScape Chat ’07](https://fontstruct.com/fontstructions/show/855573) by WolfieMario, unmodified, under Creative Commons Attribution–NonCommercial–ShareAlike.
- The wiki themes use colors based on the [OSRS Wiki](https://oldschool.runescape.wiki/).

## License

The code is available under the [MIT License](LICENSE), so you can use it however you like as long as you keep the license notice. That doesn't cover the game artwork or the font inside `index.html`. If you reuse the project, follow their terms or remove them.
