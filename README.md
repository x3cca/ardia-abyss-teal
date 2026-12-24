# Abyss Teal for Ardia

A dark and light theme for the [Ardia browser](https://ardia.dev), based on the speckled "Abyss Blue" casing of the Lenovo 500w Gen 3, pushed darker and towards teal. Pale text like the flecks in the paint, with a red accent on the selected tab. The light version flips it: pale grey-teal surfaces, dark teal text, same red.

Made on Ardia 0.2.53 on Linux.

![New tab page and sidebar in Abyss Teal](screenshot.png)

## Install (Linux and macOS)

1. Copy the theme into Ardia's themes folder:

   ```bash
   mkdir -p ~/.config/ardia/themes
   curl -fL https://raw.githubusercontent.com/x3cca/ardia-abyss-teal/main/abyss-teal.json -o ~/.config/ardia/themes/abyss-teal.json
   ```

2. Set the theme in `~/.config/ardia/config.json`. If the file already exists, just add the `theme` key:

   ```json
   { "theme": "abyss-teal" }
   ```

Ardia applies it when you save. Set `theme` to `null` to turn it off.

On Linux, Command Line 0.12.1 and older save `ardia theme` changes to a folder Ardia doesn't read, so edit the files directly.

## Teal speckled background

The window background belongs to your Ardia profile, not the theme file. In **Settings › Profiles**, set the colour yourself, or run one of these with Ardia open. They replace the look of your default profile.

Dark, `#122E36`:

```bash
ardia call profiles.setLook --params '{"profile":"default","color":"blue","theme":{"stops":[{"color":{"r":0.071,"g":0.18,"b":0.212,"a":1},"x":0.27,"y":0.4}],"intensity":0.85,"grain":0.6,"texture":"grain","translucency":1,"mode":"dark"}}'
```

Light, `#C3D6DB`:

```bash
ardia call profiles.setLook --params '{"profile":"default","color":"blue","theme":{"stops":[{"color":{"r":0.765,"g":0.839,"b":0.859,"a":1},"x":0.27,"y":0.4}],"intensity":0.85,"grain":0.6,"texture":"grain","translucency":1,"mode":"light"}}'
```

A profile has one background colour, so it doesn't change when your system switches between light and dark. Run the other command to swap.

Optional: set the selected tab's glow to Soft in **Settings › Appearance**.

Unofficial. Not affiliated with Ardia or Lenovo.

## License

[MIT](LICENSE)
