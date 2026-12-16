# Multiscale Registration of Cryo-Electron Tomograms

**Machine Learning for Microscopy Hackathon 3 · Challenge 1.6 · G04_L15**

Qingsong Jiang, Chunying Wang, Shimao Deng and Yanhao Ren

[Two-page summary](docs/Project_Summary.pdf) · [Supplementary information](docs/Supplementary_Information.pdf) · [Full report](docs/Full_Report.pdf) · [Transformation matrices](results/G04_L15_display_transforms_zyx.csv) · [Viewer guide](viewer/README.md) · [Team contributions and AI use](#team-contributions-and-ai-use)

Where does each high-magnification tomogram of G04_L15 lie in the wider survey? Changes in contrast make some features difficult to recognise across magnifications. In the two close-ups of field 001 below, the small circular profile near the upper left remains visible in both images, even though the curved outlines beside it are much clearer at high magnification.

We located **12 of 14 high-magnification fields** in the medium-magnification tomogram TS014 and then registered TS014 to the low-magnification survey TS016. We did this without manually labelled correspondences or a trained registration model. We retained the initial positions of fields 006 and 008 as auxiliary markers and excluded them from the comparison of methods.

[![Fourteen field positions in TS014, with the medium and high magnification views of field 001 at right](docs/figures/TS014.png)](docs/Project_Summary.pdf)

*Figure 2. (a) Mean projection of TS014 sections 0–29. The orange box marks field 001. (b) The enlarged TS014 region above the corresponding high-magnification projection, both at the same scale.*

## How we chose the depth

We used 3D greyscale correlation to narrow the search in TS014, then compared contours across sections and scales. Several sections could match the outline of a single structure. We therefore held each candidate alignment fixed and checked whether nearby features also lined up, whether the overlap persisted in neighbouring sections and whether the fit agreed with the measured tilt images.

If a candidate failed, we tried other scales or regions. Once a candidate passed, we repeated the search at intervals of 0.01 between the two leading scales. We then refined the lateral position, angle and scale against greyscale projections at the selected depth.

**Field 004** illustrates why we revisited depth. At the nominal scale, only two of the four peripheral regions matched at section 27. Three matched at section 20, which the first search selected. Enlarging the mask by 4% brought all four into agreement at section 27.

[![Field 004 at sections 27 and 20 at nominal scale, then at section 27 with the mask enlarged by four per cent](docs/figures/field004.png)](docs/Supplementary_Information.pdf)

*Figure S1. Dark pixels mark overlap. A solid edge indicates that the adjacent region passed the check. A dashed edge indicates that it failed.*

After the same greyscale refinement, the two fits had nearly identical lateral scales (1.0374 and 1.0368 times nominal), yet their centres differed by 28 nm in depth. The organisers’ scoring routine gave the second fit a 54% higher structural similarity index (SSIM), up from 0.09406 to 0.14481.

## What the scores tell us

The second search improved SSIM in four of the 12 fields. Mean SSIM rose by 4.7%, from 0.13520 to 0.14156, with field 004 accounting for two-thirds of the gain. The mean sum of absolute differences (SAD) between projections also rose, from 483,819 to 491,904 (+1.7%), largely because of fields 005 and 007.

In **field 007**, SSIM improved in all three scoring slabs. SAD rose only in the first slab, where nine of the eleven sections initially fell outside TS014. The second fit replaced that zero padding with image data. Both the position and the image coverage changed, so the scores alone cannot tell us how much of the increase came from padding. [Table S1 and Figure S8](docs/Supplementary_Information.pdf) give the comparison across fields and the comparison between slabs for 007.

We used SSIM to select the final lateral scale. Even with the centres and orientations fixed, changing the scale by 1% of its nominal value reduced mean SSIM by about 8%. This sensitivity makes it difficult to infer a localisation error in nanometres from the score.

## How well do the tilt images constrain depth?

Across 20 views withheld from screening, 11 of 12 fits gave higher mean correlation than all four lateral shifts of 8 nm. Only five outperformed both axial shifts of the same size. Near zero tilt, a feature moves across the detector when displaced laterally, but hardly moves when displaced along the beam. These views contributed to the reconstruction. Independent landmarks at several depths would allow us to measure lateral and axial errors separately.

The [registration of TS014 to TS016](src/medium_low/README.md) showed a similar uncertainty. Changing the fitting window from 17 to 39 planes shifted the estimated centre by only 5.6 nm laterally and by 264 nm in depth. We retained both estimates in the [transformation table](results/G04_L15_display_transforms_zyx.csv).

## Explore the fields offline

We used the [annotation viewer](viewer/README.md) to plan the search. By moving a box through consecutive sections, we could see where a convincing match to one contour lost its neighbouring features. The viewer opens at the initial correlation estimates on 8-bit previews. The [published fits](results/README.md) use the original float32 reconstructions.

[Download the repository ZIP](https://github.com/ta1krelax/CryoET-Multiscale-Registration/archive/refs/heads/main.zip), extract it and double-click `viewer/index.html`. Keep the entire `viewer` folder together. A browser with built-in `DecompressionStream` support can display all 14 fields and TS014 offline without Python or the raw archives.

下载并完整解压 ZIP，双击 `viewer/index.html`，点击右上角「中文」切换语言。标注保存在当前浏览器中，可导出 JSON 或 CSV。

[![The viewer shows the survey, the proposed region in TS014 and high-magnification field 002](docs/figures/viewer.png)](viewer/README.md)

Try **field 002**. Find the dark patch near the bottom of each close-up and the small circle above it. Change **Mid Z** and the slab thickness, then use **Blink** to check whether both features stay aligned.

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

## Team contributions and AI use

Our team chose Challenge 1.6, conceived the registration method and built the initial code framework. We drew boxes around candidate regions in the viewer to decide which features to compare across sections. For fields 006 and 008, we also tried three manually selected patches per high-magnification volume. Neither field passed the checks.

Under our direction, OpenAI Codex helped complete the algorithms, ran the registration and validation experiments, analysed the results and drafted the manuscript and supplementary information. Codex also assembled the code, viewer, figures and result tables and uploaded them to this repository.

## Data and acknowledgements

N. Juraschko and T. Starborg, Rosalind Franklin Institute, provided the VC001 G04_L15 data under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Original recordings and reconstructions are available on Zenodo for [high](https://doi.org/10.5281/zenodo.24986409), [medium](https://doi.org/10.5281/zenodo.24981332) and [low](https://doi.org/10.5281/zenodo.24980867) magnifications and the [Warp tilt data](https://doi.org/10.5281/zenodo.24967910). We converted the preview intensities to eight bits and generated the projections, annotations and transformation tables. The repository excludes the original archives.

We used the Rosalind Franklin Institute's [Challenge 1.6 scoring implementation at commit 07daee4](https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3/tree/07daee431579a27525445f765c48aade109fe9da). We ran the registration experiments on 16 December 2026 using the supplied reconstructions and starter code.
