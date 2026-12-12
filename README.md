# Satellite

[Open the planet texture generator](https://ahaczewski.github.io/satellite-planet-generator/)

Create full-disc planetary textures for game skies. Satellite runs entirely in your browser. To use it offline, download [index.html](index.html) and open it locally.

## Make a planet

1. Choose one of nine geologies and shuffle the seed until you like the terrain.
2. Adjust the surface controls. Each geology has a dedicated slider, such as channel width for ancient riverbeds.
3. Pick one of 14 palettes or edit the four color swatches. Choosing another geology resets the palette to its suggested colors.
4. Choose a resolution from 512 to 4096 pixels and export a square PNG.

## Save and restore

Open **My planets** to name, load or delete presets. Satellite also remembers your last settings and the 12 most recent distinct sets of exported settings. Restore an export and save it under a name to keep it in your library.

Settings stay in local storage for this browser, profile and site. They do not sync between devices or between GitHub Pages and the standalone file. Clearing site data removes them. Imported images are processed locally and excluded from history.

## Normal maps

Use **Download both (.zip)** for a matching color PNG and normal PNG at the selected resolution. You can also download each separately. Terrain relief comes from the procedural fields, independently of palette and cloud cover.

- **Sphere + terrain** includes disc curvature. Set relief strength to zero for a smooth sphere.
- **Terrain only** adds surface detail when your shader already supplies curvature. At zero strength the normal is flat.
- Red points right, green points down and blue points toward the viewer. Use **Flip green** if your material expects green pointing up. Sample normals as linear data.

**Normal from existing PNG** estimates relief from brightness at the original resolution. Use a square full-disc image up to 4096 pixels per side. The current shape, relief, green orientation and corner controls apply. Color variations and clouds can appear as relief. Older PNGs cannot restore missing slider settings.

## Texture edges

**Stretched rim** extends the nearest rim colors into the corners to reduce bleeding when filtering. Use this with a sky material that masks the disc. Choose **Transparent corners** for a standalone sprite. **Black corners** provides an opaque black background.

Select **Raw texture** to inspect the corners. The sky previews do not affect the exported image. Apply phases and sky lighting in your game.
