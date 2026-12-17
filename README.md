# Multiscale Registration of Cryo-Electron Tomograms

Qingsong Jiang, Chunying Wang, Shimao Deng and Yanhao Ren<br>
Machine Learning for Microscopy Hackathon 3 · Challenge 1.6

[Project video](docs/Project_Video.mp4) · [Summary](docs/Project_Summary.pdf) · [Full report](docs/Full_Report.pdf) · [Supplementary information](docs/Supplementary_Information.pdf)

The two views on the right show the same patch of a frozen cell, just 28 nm apart in depth. **Which one best matches the close-up on the left?**

<table>
  <thead>
    <tr>
      <th width="33.33%">Field 004</th>
      <th width="33.33%">Section 20</th>
      <th width="33.33%">Section 27</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><img src="docs/figures/field004-high.jpg" alt="High-magnification view of field 004 with a dark ring near the lower right"></td>
      <td><img src="docs/figures/field004-z20.jpg" alt="Projection centred on section 20, where the ring is hard to distinguish"></td>
      <td><img src="docs/figures/field004-z27.jpg" alt="Projection centred on section 27, where the ring is visible again"></td>
    </tr>
  </tbody>
</table>

Follow the curved lines at the lower left and either view looks plausible. The small ring near the lower right is easier to see in section 27. Yet our first contour search picked **section 20**.

## Finding the same place at three magnifications

In [cryo-electron tomography](https://doi.org/10.1083/jcb.201304193), we combine images taken at different tilt angles to reconstruct a frozen specimen in 3D. The resulting volume is called a tomogram. At high magnification we can trace individual membranes, but we lose sight of the surrounding cell.

Each of the 14 close-ups in the G04_L15 dataset is just 0.61 µm across. To see where they sit in the cell, we first had to place them in a wider tomogram, TS014, which spans 4.49 µm. We could then locate TS014 in the low-magnification survey, TS016.

We used [3D cross-correlation](src/float_search.py) to find regions with similar patterns of light and dark. That narrowed the search, but a membrane can run through several of the 150 sections in TS014, tracing a similar arc in each.

## Why we passed over section 27

We ranked the sections by how closely their contours matched the outlines at the centre of the close-up. For each candidate, we held the alignment fixed and checked the features above, below and on either side. At least three of those four regions had to match. We also checked nearby sections and 21 tilt images.

For field 004, **section 27 matched the centre better than section 20**. Yet only two of the four surrounding regions lined up in section 27. Section 20 passed with three.

The mismatch at the edges gave us a reason to revisit the scale. Our starting scale came from the voxel sizes of the two scans, 1.1 nm in field 004 and 4 nm in TS014. Enlarging the close-up by 4% leaves the centre fixed but shifts a feature 250 nm away by 10 nm.

The first contour search jumped straight from 1.00× to 1.10× the nominal scale. In a [second pass](src/contours.py), we tested the scales in between at intervals of 0.01×. At **1.04×**, all four regions lined up in section 27.

[![Contour overlap for field 004 at sections 27 and 20 at nominal scale, then at section 27 with the high-magnification mask enlarged by 4%](docs/figures/field004.png)](docs/Supplementary_Information.pdf)

*Dark pixels mark overlapping contours. Dashed edges mark failed checks. In the middle panel the ring is mostly orange. In the right panel it turns dark as the two outlines coincide.*

Why make this adjustment so early? Our [final refinement](src/refine.py) could shift, rotate and resize the image, but it held depth fixed. Both fits ended up at almost the same scale, 1.0374× and 1.0368×. By then, the first fit was already committed to section 20.

## Beyond field 004

**Twelve of the 14 fields passed the automated checks** without hand-labelled landmarks or a trained registration model. We compared four ways of placing those same 12 fields, using the challenge organisers’ [scoring routine](evaluation/README.md).

Higher structural similarity (SSIM) means the local patterns agree more closely. A lower sum of absolute differences (SAD) means the pixel intensities are closer. We used SSIM to choose the final scale, so the score alone cannot tell us the position error in nanometres.

| Method | Field 004 SSIM ↑ | Mean SSIM ↑ | Mean SAD ↓ |
| --- | ---: | ---: | ---: |
| Initial 3D correlation | 0.06607 | 0.08245 | 519,778 |
| Direct refinement of the initial position | 0.13780 | 0.13695 | 492,587 |
| One contour pass, then refinement | 0.09406 | 0.13520 | **483,819** |
| Two contour passes, then refinement | **0.14481** | **0.14156** | 491,904 |

Refining the initial position directly gave a slightly higher mean SSIM than a single contour pass. The **two-pass search** improved mean SSIM by **4.7% over one pass** and **3.4% over direct refinement**.

The benefit was concentrated in [four fields](results/scores.csv). In field 004 alone, SSIM rose **54%** from one pass to two, accounting for two-thirds of the net gain. The second pass also increased mean SAD by 1.7%, mainly because of [fields 005 and 007](results/README.md#how-scale-affected-depth-selection).

## Where the map is most reliable

[![Map of the fourteen fields in TS014 with field 004 left of centre and field 001 enlarged at right](docs/figures/TS014.png)](docs/Project_Summary.pdf)

*Field 004 lies just left of centre. The orange box marks field 001, shown at both magnifications on the right. Fields 006 and 008 failed the checks and appear only at their estimated starting positions.*

Would the microscope images look different if we moved a field by 8 nm? We shifted each fit in both directions along each axis and compared the projections with [20 tilt images withheld from screening](results/tilt_checks.csv). In 11 of 12 fields, the original fit gave a higher correlation than all four sideways shifts. Only five did better than both shifts in depth. Near zero tilt, moving a feature along the electron beam barely changes where it appears on the detector.

We saw the same pattern when we used TS014 as a template to [locate it in the wider survey, TS016](src/medium_low/README.md). Widening the fitting window from 17 to 39 planes moved the estimated centre just 5.6 nm sideways but 264 nm in depth. We kept both estimates in the [transformation table](results/G04_L15_display_transforms_zyx.csv).

## What we learned

For field 004, the crucial step was to check the scale **while we could still change the depth**. That brought the ring and its surroundings into agreement at section 27. Across the 12 accepted fields, the two-pass search gave the closest average match in structure. We can now follow a point from a close-up into the wider survey, with more confidence in its lateral position than its depth. The tilt images also contributed to the reconstruction, so measuring the error in each direction will require independent landmarks.

---

## Explore the data

<details>
<summary>Open the offline viewer</summary>

[Download the repository ZIP](https://github.com/ta1krelax/CryoET-Multiscale-Registration/archive/refs/heads/main.zip), extract it and open `viewer/index.html`. Keep the `viewer` folder together. The [viewer](viewer/README.md) runs offline in browsers with `DecompressionStream` support.

[![Offline viewer showing TS014, a crop of the selected region and high-magnification field 002](docs/figures/viewer.png)](viewer/README.md)

In **field 002**, follow the small circle above the dark patch as you change **Mid Z**. **Blink** alternates between the two views. The viewer starts from initial estimates on 8-bit previews and keeps the scale fixed. The [published fits](results/README.md) use the original float32 volumes and allow scale to vary.

完整解压 ZIP 后打开 `viewer/index.html`，点击右上角「中文」切换语言。标注保存在当前浏览器中，可导出 JSON 或 CSV。

</details>

<details>
<summary>Reproduce the scores and registration</summary>

For a lightweight checkout without the preview volumes, run the following commands. Skip this step if you already extracted the ZIP.

```sh
git clone --depth=1 --filter=blob:none --sparse https://github.com/ta1krelax/CryoET-Multiscale-Registration.git
cd CryoET-Multiscale-Registration
git sparse-checkout set src evaluation results
```

From the repository root, use the Python standard library to check the stored matrices and reproduce the summary statistics.

```sh
python evaluation/replay.py --check
python results/summary.py
```

- [Recompute SSIM and SAD from the original images](evaluation/README.md)
- [Run the high-to-medium registration](src/README.md)
- [Repeat the medium-to-low fit with both depth windows](src/medium_low/README.md)
- [Interpret the matrices, scores and tilt checks](results/README.md)
- [Verify or regenerate the viewer previews](viewer/README.md#optional-checks-and-regeneration)

</details>

<details>
<summary>Data, credits and downloads</summary>

N. Juraschko and T. Starborg of the Rosalind Franklin Institute released VC001 G04_L15 under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Zenodo hosts the [high](https://doi.org/10.5281/zenodo.24986409), [medium](https://doi.org/10.5281/zenodo.24981332) and [low](https://doi.org/10.5281/zenodo.24980867) magnification data and the [Warp tilt data](https://doi.org/10.5281/zenodo.24967910). We generated the 8-bit previews, projections, annotations and transformations from the supplied data.

Our approach drew on [multiscale X-ray tomography](https://doi.org/10.1038/s41598-025-20372-4). We evaluated the fits with the Rosalind Franklin Institute’s [Challenge 1.6 scorer](https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3/tree/07daee431579a27525445f765c48aade109fe9da).

The team designed the registration method, wrote the initial code and inspected candidate regions. OpenAI Codex assisted with implementation, experiments, analysis, figures and writing.

[Download the video (MP4, 74 MB)](https://raw.githubusercontent.com/ta1krelax/CryoET-Multiscale-Registration/main/docs/Project_Video.mp4)

</details>
