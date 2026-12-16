# Reproduce the high-to-medium registration

This directory contains the search and fitting code for the 14 G04_L15 high-magnification fields and the TS014 survey. To check the released transforms without running a new search, see [score replay](../evaluation/README.md). A [separate script](medium_low/README.md) maps the TS014 survey to TS016 at low magnification.

## Set up the environment

Run the commands from the repository root in a fresh Python 3.13 environment. The tests run on the CPU and require no microscope files. The full pipeline uses the organisers' [scorer at commit 07daee4](https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3/tree/07daee431579a27525445f765c48aade109fe9da). Reuse the checkout from the evaluation instructions if available.

```sh
python -m pip install -r src/requirements.txt
python src/smoke_test.py
git clone https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3.git ../ML4MicroscopyHackathon3
git -C ../ML4MicroscopyHackathon3 checkout 07daee431579a27525445f765c48aade109fe9da
```

## Prepare the data

Download the three archives by Nikolai Juraschko and Tobias Starborg, Rosalind Franklin Institute, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Keep the published filenames in `archives/`.

| Input | Archive size | Members used |
| --- | ---: | --- |
| [IsoNet high](https://doi.org/10.5281/zenodo.24986409) | 41.10 GB | 14 float32 `corrected_iter30` volumes |
| [IsoNet medium](https://doi.org/10.5281/zenodo.24981332) | 23.23 GB | TS014 float32 `corrected_iter30` volume |
| [Warp processing](https://doi.org/10.5281/zenodo.24967910) | 116.67 GB | TS014 tilt stack and XML geometry |

```sh
python src/prepare.py --archives archives --data data
```

The extractor streams selected members to disk and verifies SHA-256 digests. This leaves approximately 2.12 GB in `data/`. The published Warp filename contains `WarProcessed`. [The manifest](inputs.json) lists all internal paths, short names, hashes and image shifts derived from acquisition metadata. If you already have these files, place them directly under `data/` using the short names (`TS001.mrc` through `TS015.mrc`, `TS014.st` and `TS014.xml`).

For correlation alone, use `--isonet-only` with the extractor, then run `python src/register.py --data data --output runs/initial --initial-only`. This omits the Warp download and stops after the first 3D search.

## Register and score

Start with one field, then run all 14 in a separate output directory.

```sh
python src/register.py --data data --output runs/sample --fields 001 --scorer-src ../ML4MicroscopyHackathon3/src
python src/register.py --data data --output runs/full --scorer-src ../ML4MicroscopyHackathon3/src
```

Even the single-field run uses all 15 IsoNet volumes to calibrate the relation between image shift and position. Only the requested fields proceed to contour matching and refinement. If the pinned scorer is installed, omit `--scorer-src`. Keep Python assertions enabled. A single field worker is the default. Increasing `--workers` parallelizes fits and increases peak RAM usage. The shared float64 spline coefficients alone occupy about 1.51 GB. Each official score also resamples the survey. The lateral scale sweep is usually the most expensive stage.

## How the search works

1. [Find the approximate location](float_search.py). Bandpass the native float32 data, evaluate normalized cross-correlation at 8 nm sampling and use image shifts to seed weak peaks. Search at 4 nm sampling for local position and in-plane angle.
2. [Rank shape candidates](contours.py). Compare binary masks across 150 sections and a 33 × 33 translation grid at 16 relative scales from 0.5 to 2.0. Rank by chance-corrected overlap. Test peripheral sectors, neighboring slabs and 21 even-indexed measured tilts at each proposed pose.
3. Subdivide the interval between the two highest-ranking distinct scales at 0.01 increments, including both endpoints, only after a coarse candidate passes. For a rejected field, test neighboring survey regions and the original correlation peak. TS006 and TS008 also have three manually chosen alternate high-magnification anchor patches each. The driver stops for review if a retry now passes, since neither field passed those checks in the reported experiment.
4. [Fit the greyscale residual](refine.py). Keep the selected depth fixed while fitting lateral translation, angle and scale. Sweep the lateral ratio at the fitted centre. Recompute SSIM and projection SAD using the unmodified challenge function with a fresh copy-on-write high volume.
5. [Check measured projections](tilts.py). A shared calibration uses the TS014 survey and 41 measured views. Compare the final fit against six displacements of 8 nm on the 20 odd-indexed views withheld from the acceptance rule.

## Outputs and interpretation

- `search.json` stores initial placements for all fields. Each field's coarse and fine JSON files record the candidate ranks and attempted checks. Rejected fields have an alternatives log.
- `*_gray.json` and `*_scale.json` contain the accepted fits and scale sweeps. Each `*_result.json` contains the initial and displayed scores. Automatically accepted fields also include the projection checks.
- `transforms.csv` follows the high-to-medium portion of the [published table](../results/G04_L15_display_transforms_zyx.csv). Apply each row-major 4 × 4 matrix to a zero-based high-grid column vector `[z, y, x, 1]` to get TS014 coordinates. Positive in-plane angles rotate clockwise with y increasing downward.

In the reported run, 12 fields passed automatically. TS006 and TS008 retain their initial positions as auxiliary markers, excluded from paired method comparisons. For TS001, expect a centre near (687.93, 785.41, 4) in x, y, z order and SSIM near 0.11557. Small numerical differences may change optimizer stopping points across systems.

The thresholds, search windows and geometry are specific to this acquisition. The final SSIM is an in-sample fit statistic because it also guides scale selection. The withheld tilts contributed to the reconstruction, so they measure consistency with the acquired data. Absolute localization error would require independent landmarks.
