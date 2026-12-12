# Satellite

[Open the planet texture generator](https://ahaczewski.github.io/satellite-planet-generator/)

Create full-disc planetary textures for game skies. Satellite runs entirely in your browser. To use it offline, download [index.html](index.html) and open it locally.

## Make a planet

1. Choose one of nine geologies and shuffle the seed until you like the terrain.
2. Adjust the surface controls. Each geology has a dedicated slider, such as channel width for ancient riverbeds.
3. Pick one of 14 palettes or edit the four color swatches. Choosing another geology resets the palette to its suggested colors.
4. Choose a resolution from 512 to 4096 pixels and export a square PNG.

To recreate a planet, keep the seed, geology, slider values and colors. The seed alone reproduces only the random inputs.

## Texture edges

**Stretched rim** extends the nearest rim colors into the corners to reduce bleeding when filtering. Use this with a sky material that masks the disc. Choose **Transparent corners** for a standalone sprite. **Black corners** provides an opaque black background.

Select **Raw texture** to inspect the corners. The sky previews do not affect the exported image. Apply phases and sky lighting in your game.
