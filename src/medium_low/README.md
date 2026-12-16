# SI S4 · Register TS014 to TS016

This optional CPU experiment maps the 4 nm survey volume to the 14 nm overview. It uses float32 IsoNet volumes and fits two depth windows by normalized cross-correlation. The challenge score does not enter either fit.

Run from the repository root using the [main environment](../README.md). This step only needs NumPy and SciPy for previously extracted inputs. Install zstandard for archive extraction.

| Local file | Published archive member basename | Source |
| --- | --- | --- |
| `data/TS014.mrc` | `G04_L15_ts_014_40__00Apx_corrected_iter30.mrc` | [Medium](https://doi.org/10.5281/zenodo.24981332) |
| `data/TS016.mrc` | `G04_L15_ts_016_140__00Apx_corrected_iter30.mrc` | [Low](https://doi.org/10.5281/zenodo.24980867) |

Nikolai Juraschko and Tobias Starborg, Rosalind Franklin Institute, released both volumes under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The [medium](../inputs.json) and [low](input_016.json) manifests provide archive paths and SHA-256 digests. Place the files under the short names above or add `--archives archives` to extract missing files directly from the two original archives. Use `--verify-only` to stop after checking both inputs.

```sh
python src/medium_low/register.py --data data --output runs/medium_low
```

A 28 nm grid search finds the initial region. The 14 nm search estimates the local position and in-plane angle. The central fit then adjusts translation, angle and a common XYZ scale using 17 resampled planes. The broad fit tests a second depth window using 39 planes and an acquisition-specific scan over TS016 indices 480–541.

`transforms.json` contains the two forward and inverse 4 × 4 matrices, centres, angles and sampling ratios. Each forward matrix maps a zero-based TS014 voxel column `[z, y, x, 1]` to TS016. Compare the results with the last two rows of the [published matrix table](../../results/G04_L15_display_transforms_zyx.csv). The central and broad fits place the survey centre at TS016 sections 523.49 and 504.62, respectively. Their depth difference illustrates sensitivity to the selected slab. The script records intermediate search and fit diagnostics separately.
