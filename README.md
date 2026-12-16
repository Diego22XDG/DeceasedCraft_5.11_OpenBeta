# DeceasedCraft 5.11 Open Beta

Help translate DeceasedCraft, or report a bug in [Issues](https://github.com/TqLxQuanZ/DeceasedCraft_5.11_OpenBeta/issues).
Make sure you have a minimal knowledge of Github to know how to use Pull Request and forking, it'll help your life a lot.

## How to translate (Modpack)

1. Open the [lang folder](kubejs/assets/deceasedcraft/lang) and click the file for your language, such as `fr_fr.json`.
2. Click the **pencil icon** to edit. If GitHub asks you to fork, accept.
3. Fix a line, or copy a missing one from `en_us.json` and translate it.
4. Click **Commit changes**, then **Propose changes**, then **Create pull request**.

That's it! Small changes are welcome, and you don't need to finish the whole file.

If you couldn't find the existing language file, create a new file named with your [language code](https://minecraft.wiki/w/Language).

## How to translate (Mods)

1. Open the mod's `.jar` file from your `mods` folder with [7-Zip](https://www.7-zip.org/) or WinRAR.
2. Go to `assets/<mod id>/lang/`. `en_us.json` is the English text. If your language is there too, check which lines it's missing.
3. In this repo, open or create `kubejs/assets/<mod id>/lang/<language code>.json`, such as `kubejs/assets/vinery/lang/fr_fr.json`.
4. Add only the lines that are missing or wrong, then create a pull request as above.

The mods we already have are in the [assets folder](kubejs/assets).

**Immersive Vehicles:** please don't send those translations here, because they're very large. Send them to the [mod's author](https://github.com/DonBruce64/MinecraftTransportSimulator) or the vehicle pack's author instead, so everyone who uses the mod gets them.

## Rules

Only translate the text on the **right**:

```json
"item.deceasedcraft.police_badge.description": "§6Gives a chance to find pistol ammunition when looting containers."
```

- Keep codes like `§6`, `&b`, `&r`, `%s` and `\n`.
- End every line with a comma, except the last one.
- Leave out lines you haven't translated. The game will show them in English.
- Don't edit `en_us.json`.

## Images

Translated images go in `kubejs/assets/deceasedcraft/textures/<language code>/`. Use the [zh_cn folder](kubejs/assets/deceasedcraft/textures/zh_cn) as an example, and keep the same folders, file names and image size.

## Credits

Thank you to [everyone who translated](https://github.com/TqLxQuanZ/DeceasedCraft_OpenBeta/graphs/contributors) the previous version!
