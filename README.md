# Multiscale registration of cryo-electron tomograms

**Machine Learning for Microscopy Hackathon 3 · Challenge 1.6 · G04_L15**

Qingsong Jiang, Chunying Wang, Shimao Deng and Yanhao Ren

[Two-page summary](docs/Project_Summary.pdf) · [Supplementary information](docs/Supplementary_Information.pdf) · [Full report](docs/Full_Report.pdf) · [Transformation matrices](results/G04_L15_display_transforms_zyx.csv) · [Viewer guide](viewer/README.md) · [Team contributions and AI use](#team-contributions-and-ai-use)

Where do 14 independently reconstructed high-magnification fields lie in the same medium-magnification survey? We located 12 fields automatically in TS014. The other two, TS006 and TS008, retain their initial positions as auxiliary markers. We report their scores separately from the comparison of registration methods.

## Explore the fields offline

**[Download the repository ZIP](https://github.com/ta1krelax/CryoET-Multiscale-Registration/archive/refs/heads/main.zip)**, extract it and double-click `viewer/index.html`. Keep the entire `viewer` directory together. The English and Chinese interface runs locally in a browser with built-in `DecompressionStream` support. All 14 high-magnification fields and the TS014 survey are included as 8-bit previews. No Python installation or raw data download is needed to explore them.

下载并完整解压 ZIP，双击 `viewer/index.html`，点击右上角「中文」切换语言。标注保存在当前浏览器中，可导出 JSON 或 CSV。

[![The manual annotation viewer shows the survey, corresponding medium crop and field TS002](docs/figures/viewer.png)](viewer/README.md)

**How the viewer informed the algorithm.** We used the viewer to plan the search by following recognisable contours through consecutive sections. A plausible match in one projection can lose its neighbouring features as the depth changes. This observation motivated a check of the surrounding structures and adjacent sections before refining scale and position.

Try **TS002**. Follow the dark patch near the bottom of both close-ups and the small circular feature above it. Vary **Mid Z** and the slab thickness, then use **Blink** to inspect displacement. Save several candidate positions and export them as JSON or CSV. The viewer starts from correlation hints at the nominal scale. The [published fits](results/) use the original float32 volumes and include scale refinement.

## Registration and results

1. **Find a candidate region.** Search the survey by 3D correlation, using the recorded image shifts to help place weak peaks.
2. **Match contours across depth.** Compare binary masks over 150 sections at 16 scale factors from 0.5 to 2.0. Check neighbouring structures, adjacent slices and 21 tilt views. If a candidate fails, try other scales or regions.
3. **Refine accepted matches.** Search between the two leading scale factors in 0.01 steps. Fit translation, in-plane rotation and lateral scale to greyscale projections at the selected depth.

<img src="docs/figures/TS014.png" alt="Fourteen high-magnification footprints and their centres in the TS014 survey" width="620">

*Mean projection of TS014 sections 0–29. Outlines indicate the mapped fields of view. The scale bar represents 500 nm.*

| Registration stage on the same 12 fields | Mean SSIM ↑ | Mean projection SAD ↓ |
| --- | ---: | ---: |
| Initial 3D correlation | 0.08245 | 519,778 |
| One contour pass with refinement | 0.13520 | 483,819 |
| Two contour passes before refinement | 0.12086 | 502,556 |
| Two passes with greyscale fitting and final scale selection | 0.14156 | 491,904 |

The two-pass result had the highest mean SSIM. A single contour pass followed by refinement gave the lowest mean projection SAD (sum of absolute differences). Across **all 14 displayed positions**, including the two auxiliary markers, mean SSIM was 0.12897 and mean projection SAD was 493,967.

On 20 tilt views held out from candidate screening, 11 of 12 fits outperformed all four lateral displacements of 8 nm. Only five outperformed both depth displacements of 8 nm. These views contributed to the reconstruction, so the comparison measures consistency. Absolute localisation error remains unknown.

## Reproduce the analysis

To download just the code and result tables without the preview volumes, use a sparse checkout. Skip this step if you already extracted the ZIP.

```sh
git clone --depth=1 --filter=blob:none --sparse https://github.com/ta1krelax/CryoET-Multiscale-Registration.git
cd CryoET-Multiscale-Registration
git sparse-checkout set src evaluation results
```

From the repository root, these two commands use only the Python standard library. They validate the stored high-to-medium matrices and reproduce the summary statistics.

```sh
python evaluation/replay.py --check
python results/summary.py
```

| Task | Instructions |
| --- | --- |
| Recompute SSIM and SAD on the original float32 data | [Official scorer replay](evaluation/README.md) |
| Extract inputs and run high-to-medium registration | [Algorithm and setup](src/README.md) |
| Repeat the medium-to-low fit with two depth windows | [TS014 to TS016, Section S4](src/medium_low/README.md) |
| Interpret the matrices, stage scores and tilt checks | [Results and coordinates](results/README.md) |
| Verify or regenerate the offline preview data | [Preview preparation](viewer/README.md#optional-checks-and-regeneration) |

The last two rows of the matrix table describe the medium-to-low experiment. Fitting 17 central planes places the survey centre at TS016 section 523.49. Including 39 planes shifts the estimate to section 504.62. We retain both fits to show how the depth estimate depends on the selected slab.

## Team contributions and AI use

**Our team** selected Challenge 1.6, conceived the overall registration approach and built the initial code framework. During early exploration, we manually positioned bounding boxes over candidate regions in the medium-magnification survey using the [annotation viewer](viewer/README.md). These observations guided our decision to match contours across depth before refining the alignment with greyscale intensities.

**OpenAI Codex** worked under our direction to complete the algorithm implementation, run the registration and validation experiments, analyse the results and draft the manuscript and supplementary information. Codex also organised the source code, viewer, figures and result tables and pushed them to this GitHub repository.

## Data and acknowledgements

N. Juraschko and T. Starborg, Rosalind Franklin Institute, provided the VC001 G04_L15 data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Original recordings and reconstructions are available on Zenodo for [high](https://doi.org/10.5281/zenodo.24986409), [medium](https://doi.org/10.5281/zenodo.24981332) and [low](https://doi.org/10.5281/zenodo.24980867) magnifications and the [Warp tilt data](https://doi.org/10.5281/zenodo.24967910). We converted the preview intensities to eight bits and generated the projections, annotations and transformation tables. The repository excludes the original archives.

We used the Rosalind Franklin Institute's [Challenge 1.6 scoring implementation at commit 07daee4](https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3/tree/07daee431579a27525445f765c48aade109fe9da). The supplied reconstructions, published methods and starter code predate our work. The registration experiments took place on 16 December 2026.
