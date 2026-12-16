# Manual cryo-ET registration viewer

We used this interactive viewer to plan the registration algorithm. By following contours through adjacent slices, we could identify useful landmarks, compare candidate depths and check whether a proposed match survived a change in slab thickness. The viewer lets reviewers repeat that reasoning and annotate their own candidate positions.

## Run locally

Download or clone the repository and extract it first. Open **[index.html](index.html)** in a browser with built-in `DecompressionStream` support. Keep the entire `viewer` folder together. The viewer works offline without a Python environment or a server. Choose **中文** to switch to Chinese.

The preview data use approximately 408 MB on disk. The browser loads only the current high field and the required medium slices. The first view loads about 30 MB. If a browser blocks local scripts, serve the repository from its root with `python -m http.server 8000 --bind 127.0.0.1`, then open [the local viewer](http://127.0.0.1:8000/viewer/).

## Try field 002

1. Compare the dark patch near the bottom of the two close-ups. Look for the small circle above and to the left. Select **All fields** to see the other tentative locations on the TS014 map.
2. Click a landmark on the right, then the corresponding point in the middle. Scroll to zoom both views. Drag the middle image or use the arrow keys to adjust the match.
3. Vary **Mid Z** and the slab thickness. Check adjacent sections with **Link depths** enabled. Try **Red / cyan**, **Blend** or **Blink** to inspect remaining displacement.
4. Click **Save** for each candidate you want to keep. **Records** lets you restore previous candidates or import a JSON backup. **Export** downloads JSON or CSV, including the transform for each saved record. Annotations stay in the current browser. Export them before clearing storage, moving folders or switching devices.

Press **?** for the complete guide. The initial hints come from 3D normalized cross-correlation on the preview data. Fields 006 and 008 have weak hints, marked with asterisks. The hints and manual records are exploratory. For the refined fits and official scores, see the [project results](../results/).

## Data and coordinate conventions

The viewer includes all slices of the G04_L15 IsoNet `corrected_iter30` high and medium volumes.

| Volume | Dimensions in X × Y × Z | Voxel size |
| --- | --- | --- |
| 14 high fields, TS001–TS013 and TS015 | 552 × 552 × 68 | 1.1 nm |
| Medium reference TS014 | 1122 × 1122 × 150 | 4 nm |

A 607.2 nm high field spans 151.8 medium pixels. The manual transform uses the fixed ratio 1.1 / 4.0, translation and in-plane rotation. Coordinates start at zero with X to the right, Y down and positive angles clockwise. The exported `T_zyx` matrix maps a high-grid column vector `[z, y, x, 1]` to the medium grid. Its depth offset is `mid_z − 0.275 × high_z`.

For display, float32 voxels were mapped to `clip(round((value + 2) × 64), 0, 255)`. Geometry and slice count are unchanged. Compression is lossless relative to those 8-bit previews. Thumbnails average high slices 29–39. Each panel adjusts contrast independently. Use the original float32 volumes for scoring.

Source data by N. Juraschko and T. Starborg, G04_L15 (2026), released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The [high](https://doi.org/10.5281/zenodo.24986409) and [medium](https://doi.org/10.5281/zenodo.24981332) records contain the original reconstructions.

## Optional checks and regeneration

With Python and NumPy installed, run these commands from the repository root. The first checks all 29 decoded preview chunks against their SHA-256 digests. The second regenerates those data chunks in a new directory from the extracted high and medium MRC files, retaining the original filenames.

```sh
python viewer/previews.py
python viewer/previews.py --mrc-root /path/to/extracted/data --output /path/to/new-preview-data
```

The viewer stores the high volumes individually and TS014 in ten-slice chunks. Each chunk encodes byte differences along Z and Y, then uses zlib compression and base64 so that local files can load on demand.
