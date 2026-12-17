# Multiscale Registration of Cryo-Electron Tomograms

**Machine Learning for Microscopy Hackathon 3 · Challenge 1.6 · G04_L15**

Qingsong Jiang, Chunying Wang, Shimao Deng and Yanhao Ren

**[Two-minute video](docs/Project_Video.mp4)** · English narration and captions · [Download MP4 (74 MB)](https://raw.githubusercontent.com/ta1krelax/CryoET-Multiscale-Registration/main/docs/Project_Video.mp4)

[Two-page summary](docs/Project_Summary.pdf) · [Supplementary information](docs/Supplementary_Information.pdf) · [Full report](docs/Full_Report.pdf) · [Transformation matrices](results/G04_L15_display_transforms_zyx.csv) · [Viewer guide](viewer/README.md) · [Team contributions and AI use](#team-contributions-and-ai-use)

A transmission electron microscope forms an image from electrons that pass through a thin specimen. It can reveal the membranes that surround vesicles inside a cell. In cryo-electron microscopy, rapid cooling turns water into [vitreous ice](https://doi.org/10.1017/S0033583500004297) before crystals can form. This preserves the arrangement of cellular structures in their hydrated state.

A single image can superimpose membranes that lie at different depths. In [cryo-electron tomography](https://doi.org/10.1083/jcb.201304193), we can separate them by tilting the specimen and combining the resulting projections into a three-dimensional volume, or tomogram. At high magnification, we see finer detail but lose much of the surrounding cell. **Where does each close-up belong in the wider survey?**

In G04_L15, we located **12 of 14 high-magnification fields** in the medium-magnification tomogram TS014 and then registered TS014 to the low-magnification survey TS016. The 12 accepted fits required neither manually marked landmarks nor a trained registration model.

[![Fourteen field positions in TS014, with the medium and high magnification views of field 001 at right](docs/figures/TS014.png)](docs/Project_Summary.pdf)

*Figure 2. (a) Mean projection of TS014 sections 0–29. The orange box marks field 001. (b) The enlarged TS014 region above the corresponding high-magnification projection, both at the same scale. Fields 006 and 008 mark initial estimates that did not pass the checks.*

## How we found field 001

Look at the small circle near the upper left of each close-up in Figure 2b. The curved outlines beside it are clearer at high magnification, yet their positions relative to the circle hardly change. The algorithm searches for this pattern of light and dark regions in three dimensions.

Drawing on [multiscale X-ray CT](https://doi.org/10.1038/s41598-025-20372-4), we used the smaller volume as a template. Field 001 has 1.1 nm voxels and TS014 has 4 nm voxels. We sampled both on an 8 nm grid and suppressed broad changes in brightness and fine noise.

Imagine sliding the template through TS014. At each position, [normalised cross-correlation](src/float_search.py) compares the two greyscale patterns after accounting for local brightness and contrast. The score rises when bright regions coincide with bright regions and dark with dark. For field 001, the peak placed the centre at **(684.5, 786.5, 8.5)** in TS014 voxels (x, y, z). We searched around this peak at 4 nm intervals, allowing small in-plane rotations.

## How we checked the depth

At the proposed lateral position, we compared [contours](src/contours.py) from the centre of the high-magnification volume with all 150 sections of TS014. Similar outlines can occur at several depths. We held each candidate alignment fixed and checked whether nearby features also lined up, whether the overlap persisted in neighbouring sections and whether the fit agreed with the measured tilt images.

If a candidate failed, we tried other scales or regions. Once a candidate passed, we searched between the two leading scales in steps of 0.01. At the selected depth, we [refined position, angle and lateral scale](src/refine.py) by maximising the correlation between greyscale projections. The final centre of field 001 was **(687.93, 785.41, 4.00)**.

**Field 004** illustrates why we checked the surroundings. At the nominal scale, only two of four peripheral regions matched at section 27. Three matched at section 20, which the first search selected. Enlarging the mask by 4% brought all four into agreement at section 27. This moved the estimated centre by 28 nm in depth.

[![Field 004 at sections 27 and 20 at nominal scale, then at section 27 with the mask enlarged by four per cent](docs/figures/field004.png)](docs/Supplementary_Information.pdf)

*Figure S1. Dark pixels mark overlap. A solid edge indicates that the adjacent region passed the check. A dashed edge indicates that it failed.*

Fields 006 and 008 gave weak correlation peaks. We estimated their lateral positions from microscope image shifts calibrated against the stronger matches. Neither field passed the checks. We kept both as auxiliary markers and excluded them from all paired comparisons.

## Placing the fields in the low-magnification survey

We then used TS014 itself as the template in a [3D correlation search of TS016](src/medium_low/README.md). A point in field 001 can now be mapped first into TS014 and then into TS016. The depth remains uncertain. Increasing the fitting window from 17 to 39 planes shifted the centre of TS014 by only 5.6 nm laterally but by 264 nm in depth. We retained both estimates in the [transformation table](results/G04_L15_display_transforms_zyx.csv).

We saw a similar pattern when we checked the high-magnification fits against [20 tilt views withheld from screening](results/tilt_checks.csv). Eleven of 12 fits gave higher mean correlations than all four lateral shifts of 8 nm. Only five outperformed both axial shifts of the same size. Near zero tilt, moving a feature along the beam barely changes its position on the detector. The views contributed to reconstruction, so independent landmarks would help measure absolute errors.

## What the challenge score measures

After locating the fields, we made one last adjustment to the lateral scale for the challenge. Maximising the structural similarity index (SSIM) at fixed centres and orientations raised [mean SSIM](results/README.md#reading-the-scores) from 0.14136 to 0.14156. In a separate test, changing the scale by just 1% of its nominal value reduced mean SSIM by about 8% without moving any centre. This sensitivity makes it difficult to infer a localisation error in nanometres from the score.

<details>
<summary>How the two contour searches affected SSIM and projection differences</summary>

After the same greyscale refinement, the two fits for field 004 had similar lateral scales (1.0374 and 1.0368 times nominal). The organisers’ scoring routine gave the second fit a 54% higher SSIM, up from 0.09406 to 0.14481.

The second search improved SSIM in four of the 12 fields. Mean SSIM rose by 4.7%, from 0.13520 to 0.14156, with field 004 accounting for two-thirds of the gain. The mean sum of absolute differences (SAD) between projections also rose, from 483,819 to 491,904 (+1.7%), largely because of fields 005 and 007.

In **field 007**, SSIM improved in all three scoring slabs. SAD rose only in the first slab, where nine of the eleven sections initially fell outside TS014. The second fit replaced that zero padding with image data. Both the position and the image coverage changed, so the scores alone cannot tell us how much of the increase came from padding. [Table S1 and Figure S8](docs/Supplementary_Information.pdf) give the comparison across fields and the comparison between slabs for 007.

</details>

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
