# Replay the high-to-medium registration scores

Run the commands below from the project root. The input is the [released table](../results/G04_L15_display_transforms_zyx.csv). Each 4 × 4 matrix maps a high-magnification voxel centre `[z, y, x, 1]` to the TS014 sampling coordinates, using zero-based indices. The two TS014-to-TS016 transforms belong to a separate experiment and are skipped.

## Check the table without downloading any images

```sh
python evaluation/replay.py --check
```

This uses the Python standard library. It checks the 14 field IDs, their status, matrix geometry, centre coordinates and score ranges. The averages below come from the stored values. Recomputing image similarity requires the volumes.

| Group | Fields | Mean SSIM | Mean projection SAD |
| --- | ---: | ---: | ---: |
| Passed automated checks | 12 | 0.14156033 | 491,904.388 |
| All displayed positions | 14 | 0.12896967 | 493,966.897 |

TS006 and TS008 are auxiliary markers at their initial positions. Their scores contribute only to the second row.

## Recompute the scores

Use Python 3.13 in a fresh virtual environment. The commands below load the unmodified [organisers' scoring source](https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3/tree/07daee431579a27525445f765c48aade109fe9da/src/hackathon_alignment) directly from a sibling checkout. If you have already installed that version, omit the clone and checkout commands and the `--scorer-src` argument.

```sh
python -m pip install -r evaluation/requirements.txt
git clone https://github.com/rosalindfranklininstitute/ML4MicroscopyHackathon3.git ../ML4MicroscopyHackathon3
git -C ../ML4MicroscopyHackathon3 checkout 07daee431579a27525445f765c48aade109fe9da
```

Obtain the G04_L15 IsoNet volumes by Nikolai Juraschko and Tobias Starborg ([high magnification](https://doi.org/10.5281/zenodo.24986409), [medium magnification](https://doi.org/10.5281/zenodo.24981332), CC BY 4.0). Extract the `*_corrected_iter30.mrc` members under `warp_tiltseries/reconstruction/corrected_tomos/` into a directory such as `data/`. The script searches recursively and accepts the original filenames or short names such as `TS001.mrc`. Use only one copy of each file. The 15 required MRC files total about 1.92 GB after selective extraction.

For automatic extraction and SHA-256 verification of all 15 volumes, place the two original `.tar.zst` archives in `archives/` and run the [input preparation script](../src/prepare.py). Skip this step if the files are already extracted.

```sh
python -m pip install zstandard==0.26.0
python src/prepare.py --archives archives --data data --isonet-only
```

For one field, start with the following two float32 inputs.

| File for the first test | Shape in Z, Y, X |
| --- | --- |
| `G04_L15_ts_001_11__00Apx_corrected_iter30.mrc` | 68 × 552 × 552 |
| `G04_L15_ts_014_40__00Apx_corrected_iter30.mrc` | 150 × 1122 × 1122 |

```sh
python evaluation/replay.py --data data --scorer-src ../ML4MicroscopyHackathon3/src --field TS001
```

The expected TS001 result is SSIM 0.11556718 and mean projection SAD 472,482.969. For all 14 fields, include TS001 through TS013 and TS015 alongside TS014 and run the following command.

```sh
python evaluation/replay.py --data data --scorer-src ../ML4MicroscopyHackathon3/src
```

Each call to `check_correlations_3d` receives a fresh writable copy of the high-magnification volume because the scorer normalises slices in place. Source files are opened read-only. The output reports each measured value and its difference from the released value. The script exits with an error if the absolute difference exceeds 0.000001 for SSIM or 1 for SAD. These are numerical replay tolerances chosen for this script.

Higher SSIM and lower projection SAD indicate greater image similarity. Neither score establishes the absolute localisation error. The replay uses the fitted poses and does not repeat the registration search.
