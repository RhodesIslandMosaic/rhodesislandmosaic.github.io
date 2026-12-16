<div align="center">

<a href="https://rhodesislandmosaic.github.io/"><img src="./critical-phase-transition.jpg" alt="Critical Phase Transition fading into a mosaic of Arknights skill icons" width="100%"></a>

# Rhodes Island Mosaic

Turn any image into a mosaic built from **1,328 Arknights skill icons**.

**[Open Rhodes Island Mosaic](https://rhodesislandmosaic.github.io/)** · [Alternate site](https://rhodes-island-skill-mosaic.cheerfulhyacinth8.chatgpt.site) · [How it works](#how-it-works)

<sub>v0.9.8 &nbsp; / &nbsp; Runs in your browser &nbsp; / &nbsp; No installation required</sub>

</div>

---

Rhodes Island Mosaic recreates an image one skill icon at a time. Zoom out to see the illustration, then hover over a tile to find out which icon the tool chose. Each visit starts with one of five official wallpapers, so you can explore both modes before opening your own image.

## Make Your First Mosaic

1. Select **Open Image** or try the wallpaper already on screen.
2. Start with **200 Tiles Across**. Increase the count for finer detail or lower it to make individual icons easier to recognise.
3. Choose **Authentic** or **Enhanced**. Use **Compare with Original** to reveal the source image from either side.
4. Select **Export Image**, choose a format and size, then click **Prepare Image**. Once the file is ready, select **Download**.

Your images are processed on your device. The tool does not upload them to a server.

## Choose a Mode

| Mode | How it works | When to use it |
| --- | --- | --- |
| **Authentic** | Keeps each icon’s original colours. The choice and arrangement of icons create the image. | You want to recognise the original skill artwork up close. |
| **Enhanced** | Adjusts brightness, hue and saturation to bring the mosaic closer to the source. | Your image contains colours that are scarce in the icon palette. |

Enhanced starts on **Balanced**. Try **Subtle** for lighter correction or **High Fidelity** for a closer colour match. Use **Compare with Authentic** to see exactly what the correction changes.

## How It Works

The tool divides the image into a grid and compares each area with a precomputed colour database. It can also consider the arrangement of light and dark details inside each icon. This helps distinguish icons that share an average colour but have different shapes.

Many Arknights skills use similar reds, greens, blues and yellows. Two controls help fill gaps in that palette.

- **Floyd–Steinberg dithering** passes a tile’s remaining colour error to nearby tiles. This can smooth transitions in skies, shadows and other gradients.
- **Subpixel Mixing** groups neighbouring icons so their colours blend when viewed from a distance. If faces or lettering look soft, try a smaller group or increase **Detail Protection**.

Open **Palette Coverage** to explore the available colours. Enable **Only Icons Used in This Mosaic** to see which parts of the palette your image actually uses.

## Inspect the Details

| Control | Action |
| --- | --- |
| Scroll / drag | Zoom into the preview or pan across it. |
| **Loupe** | Magnify the area under the pointer by up to 12×. |
| **Draw Focus Area** | Mark an important region, such as a face, for closer matching. |
| **Fine Tune** | Adjust edge emphasis, colour matching and how often icons repeat. |
| **Icons** | Sort the palette by colour, lightness or filename, or import your own icons. |

## Export Options

Choose **Original Image** to keep the source dimensions, **Full Mosaic** to preserve the most tile detail, or **Custom %** to scale the full mosaic.

| Format | Best for |
| --- | --- |
| **PNG** | Lossless output, transparency and close inspection of individual icons. |
| **JPEG** | Smaller files for sharing when transparency is unnecessary. |
| **WebP** | Compact images with adjustable quality and optional transparency. |

For a 1920 × 1080 wallpaper, start with **Original Image** for everyday use. Choose **Full Mosaic** if you want people to zoom in and identify individual skills.

<details>
<summary><strong>Run Offline or Use a Custom Icon Library</strong></summary>

Open **Icons** and choose **Build Offline Copy** to save a standalone version. If you add your own icons, build the copy after importing them to keep them for future sessions. Matching filenames replace existing entries.

To run the repository locally with Python installed, open a terminal in the folder containing `index.html` and run the following command.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://localhost:8000/) in your browser. Keep `icons.json` and the five artwork files alongside `index.html` so the browser can load them.

</details>

## Credits

- [Arknights Official Fan Kit](https://www.arknights.global/fankit?type=wallpaper) — opening illustrations
- [Arknights Terra Wiki](https://arknights.wiki.gg/wiki/Category:Skill_images) — skill icon collection
- [Rhodes Island](https://arknights.wiki.gg/wiki/Rhodes_Island) — faction emblem via the Arknights Terra Wiki

Rhodes Island Mosaic is an unofficial fan project. Arknights artwork © Hypergryph. All game assets and trademarks belong to their respective owners.
