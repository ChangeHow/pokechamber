# PokeChamber

PokeChamber adds 40 Pokémon to OpenChamber's lead icons in two styles. **PokeChamber Pixel** keeps the original artwork colors. **PokeChamber Silhouette** uses the lead color, with highlights on selected icons.

## Install both packs

Use an OpenChamber build that supports `openchamber.contributes.iconPacks`.

1. Open **Settings → Extensions**.
2. In **Folder, ZIP, or URL**, enter the absolute path to the folder containing [package.json](package.json) on the OpenChamber server, or select a ZIP of this repository.
3. Choose **Add**. One installation includes both packs.

On mobile, connect to the server where you installed PokeChamber.

## Switch styles

Open the lead's menu and choose **Appearance**. Select **PokeChamber Pixel** or **PokeChamber Silhouette** in the pack picker, then choose a Pokémon. For a silhouette, pick a color too.

### PokeChamber Pixel

<img src="screenshots/pixel.webp" width="390" alt="Mobile appearance picker with all 40 Pokémon in their original colors and Rowlet selected">

### PokeChamber Silhouette

<img src="screenshots/silhouette.webp" width="390" alt="Mobile appearance picker with teal Pokémon silhouettes, a color picker and Rowlet selected">

## Sources and rights

The icons use [PokéAPI's official artwork collection](https://github.com/PokeAPI/sprites/tree/master/sprites/pokemon/other/official-artwork). [The collection's license](https://github.com/PokeAPI/sprites/blob/master/LICENCE.txt) credits The Pokémon Company with copyright in all images. Its CC0 dedication does not grant permission to redistribute third-party artwork.

Pokémon and Pokémon character names are trademarks of Nintendo. PokeChamber is an unofficial project.

[sources.json](sources.json) lists each image URL, Pokédex number, form and crop. The species names, numbers and forms come from [PokéAPI's data tables](https://github.com/PokeAPI/pokeapi/tree/master/data/v2/csv). See the [metadata license](POKEAPI-LICENSE.txt) for terms.
