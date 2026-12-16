# Registration results

[G04_L15_display_transforms_zyx.csv](G04_L15_display_transforms_zyx.csv) contains the 14 high-to-medium positions in Table 1 and two alternative medium-to-low fits from Section S4. All values use zero-based voxel centres. The centre columns use **x, y, z** for readability. The matrix acts in **z, y, x** order.

Read columns `T00` through `T33` row by row into a 4 × 4 matrix. For each voxel in the source volume, compute `T @ [z, y, x, 1]` to obtain the sampling position in the reference volume. Positive in-plane angles are clockwise with the image y-axis pointing down. For high-to-medium registration the nominal voxel ratio is 1.1/4 = 0.275. Divide `xy_ratio` by 0.275 to recover the relative scale in Table 1.

| Status | Rows | Interpretation |
| --- | ---: | --- |
| `automatic` | 12 | Accepted high-magnification fields mapped into TS014 |
| `auxiliary_initial_position` | 2 | TS006 and TS008 retain the initial proposals for visual context |
| `broad_39` | 1 | TS014 mapped into TS016 using the broader, 39-plane fit |
| `central_17` | 1 | Alternative TS014 to TS016 fit using 17 central planes |

## Comparing methods

[scores.csv](scores.csv) records the SSIM and mean projection sum of absolute differences (SAD) from the organisers' scoring routine. Higher SSIM and lower SAD indicate greater image similarity. Each row is the average of the three scored depth intervals for one field at one stage. The same 12 automatic fields form the comparison cohort in Table S1. The two auxiliary fields have only an initial row.

| Stage | Experiment |
| --- | --- |
| `initial` | Initial 3D correlation |
| `control` | Direct refinement of the initial position |
| `single` | One contour pass followed by refinement |
| `mask` | Two contour passes before greyscale fitting |
| `gray` | Two contour passes and greyscale fitting |
| `final` | Greyscale fit with final scale selection |

## Sensitivity to displacement

[tilt_checks.csv](tilt_checks.csv) reports mean normalised cross-correlation (NCC) over the 20 tilt views held out from candidate screening. Each comparison displaces the fit by 8 nm (two TS014 voxels) along one axis while holding other parameters fixed. Compare the fit to the best of the four lateral or the two axial displacements. These views contributed to the reconstruction, so the check measures consistency with the observations. It cannot establish an absolute localisation error.

From the repository root, run `python results/summary.py` to regenerate the stage means and displacement counts from the published tables. See [the supplementary information](../docs/Supplementary_Information.pdf) for details of the experiments.
