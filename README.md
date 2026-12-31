# Motions of the Local Group dwarf galaxies with Gaia DR4

Data products of "Motions of the Local Group dwarf galaxies with Gaia DR4: systemic proper motions and internal
velocity dispersions" (del Pino et al.): the catalogs of member stars, the diagnostic figures of the membership
selection, and the tables of results.

## Member stars

`members/<galaxy>_members.csv.gz`: member stars of the 63 galaxies of Table A.1 of the paper, selected with
GetGaia 2.0 (https://github.com/AndresdPM/GetGaia2) from Gaia DR4. Each file is the member file written by the run
adopted for that galaxy: the stars with a membership probability of at least 0.9 that pass the quality screening of
the code. The threshold is 0.95 in three runs tailored to the galaxy (Antlia II, Bootes III and Grus II).

The columns are those of the Gaia archive (`gaia_source`), followed by the ones that GetGaia adds. Their full
description is in the manual of the code. The most relevant ones are:

| Column | Units | Description |
|---|---|---|
| `source_id` | | Gaia DR4 source identifier |
| `parallax` | mas | Parallax with the zero point subtracted (`parallax_raw` is the listed one, `parallax_zero_point` the value subtracted) |
| `parallax_error`, `pmra_error`, `pmdec_error` | mas, mas/yr | Listed errors multiplied by the inflation factors `error_inflation_parallax` and `error_inflation` |
| `gmag`, `bpmag`, `rpmag`, `bp_rp` | mag | Magnitudes and color, with `gmag_error`, `bpmag_error`, `rpmag_error` and `bp_rp_error` |
| `corrected_flux_excess_factor` | | Flux excess factor minus its expected value at the color of the star |
| `clean_astrometry`, `clean_photometry`, `clean_classification`, `clean` | | Quality screening of the code |
| `x`, `y` | deg | Coordinates in the plane tangent to the center of the galaxy |
| `separation` | deg | Angular separation from the center |
| `elliptical_radius` | deg | Semi-major axis of the ellipse of the galaxy that passes through the star |
| `in_object_region` | | Inside the region of the galaxy |
| `membership_prob_astrometry`, `membership_prob_cmd`, `membership_prob_sky` | | Membership probability that the star would have with the astrometry, the color-magnitude diagram or the position alone |
| `membership_prob` | | Membership probability of the full model |
| `member` | | Member flag (true for every row) |

The membership model of the galaxies with a systemic line-of-sight velocity in Table A.1 includes the line-of-sight
velocities of the spectroscopic catalogs listed in Table A.2 of the paper. These velocities are not part of these
files, and neither is the probability of the velocity term of the model. They must be taken from the original
catalogs. The columns `radial_velocity` and `radial_velocity_error` are those of Gaia.

## Figures

`figures/membership/<galaxy>.pdf` and `.png`: membership selection of each galaxy. The three rows show all the
sources of the field, the sources rejected as non-members and the members. The three columns show the
color-magnitude diagram, the proper-motion plane and the plane of the sky, as logarithmic density maps.

- The stars with a line-of-sight velocity in the spectroscopic catalogs are marked on top of the density maps.
- In the proper-motion plane, the orange point and ellipses show our systemic proper motion (filled: statistical
  covariance; outline: total covariance), and the blue symbol the literature value when there is one. The insets zoom
  on them.
- In the plane of the sky, the dashed ellipse is the boundary between the region of the galaxy and the field, and the
  solid one the half-light ellipse of the fitted profile.
- The isochrones on the color-magnitude diagram of the members are drawn for illustration only. In the star-forming
  galaxies, two young isochrones (100 and 20 Myr) are added.

## Tables

`tables/table_A1_systemic_motions.csv`: systemic proper motions and line-of-sight velocities of the dwarf galaxies of
the Local Group (Table A.1 of the paper), with full precision.

| Column | Units | Description |
|---|---|---|
| `name` | | Galaxy |
| `tier` | | Information given to GetGaia (1: position; 3: position, distance, proper motion and structure; 4: run tailored to the galaxy) |
| `distance_kpc` | kpc | Distance adopted for the run |
| `n_members` | | Member stars |
| `significance` | | Detection significance |
| `pmra_uncorrected`, `pmdec_uncorrected` | mas/yr | Systemic proper motion of the member stars |
| `pmra_err_stat`, `pmdec_err_stat`, `pm_corr_stat` | mas/yr | Statistical uncertainties and their correlation coefficient |
| `pmra`, `pmdec` | mas/yr | Systemic proper motion corrected for the offset of the reference frame measured with the quasars around the galaxy |
| `pmra_err_total`, `pmdec_err_total`, `pm_corr_total` | mas/yr | Total uncertainties and their correlation coefficient |
| `quasar_corrected` | | False when no correction could be applied |
| `contaminated` | | True for tailored runs with an expected contamination between 10% and 20% |
| `stars_excluded_by_hand` | | True for the runs repeated without one or two stars (Appendix C of the paper) |
| `n_vlos` | | Member stars with a line-of-sight velocity that remain after the clipping |
| `vlos`, `vlos_err` | km/s | Systemic line-of-sight velocity and its uncertainty |
| `vlos_tied_to_reference` | | False when the velocities are not tied to the zero point of the reference catalog |

`tables/table_2_velocity_dispersions.csv`: velocity dispersions of Table 2 of the paper, as printed. Global values
(`sigma_los`, `sigma_R` and `sigma_T` in km/s; `sigma_R_muas_yr` and `sigma_T_muas_yr`, the same proper-motion
dispersions in microarcseconds per year; `beta_pos`), values at the half-light radius from the continuous profiles
(suffix `_Rh`, including the anisotropy from the three components, `beta_3D_Rh`) and numbers of annuli. Every value
has its upper and lower errors, with the suffixes `_err_plus` and `_err_minus`.

`tables/table_B2_global_fits.csv`: Table B.2 of the paper, as printed. Systemic line-of-sight velocity (`vlos_sys`,
km/s), scale of the Gaia proper-motion errors (`f`), fraction of members with inflated errors (`epsilon`), rotation
in the plane of the sky at the half-light radius (`v_rot`, km/s, positive counterclockwise) and gradient of the
line-of-sight velocity toward the east and the north (`k_E`, `k_N`, km/s per degree), each with its error (`_err`).

`tables/velocity_dispersions_in_annuli.csv`: velocity dispersions of the eight classical dwarf spheroidal galaxies in
annuli with the same effective number of stars (the points of the figure of the dispersion profiles).

| Column | Units | Description |
|---|---|---|
| `galaxy` | | Galaxy |
| `component` | | `PM` (plane of the sky) or `LOS` (line of sight) |
| `edge_in_arcmin`, `edge_out_arcmin` | arcmin | Inner and outer circularized radii of the annulus |
| `R_pc`, `R_rh` | pc, half-light radii | Information-weighted median radius of the stars |
| `n`, `neff` | | Number and effective number of stars |
| `sigma_R`, `sigma_T`, `sigma_los` | km/s | Radial, tangential and line-of-sight velocity dispersions, with `_err` and, when only an upper limit is available, `_upper` (1 sigma) |
| `beta_pos`, `beta_pos_err` | | Projected anisotropy, 1 - sigma_T^2 / sigma_R^2 |

## Citation

If you use these data, please cite the paper,
[del Pino et al. (2026), A&A, in press; arXiv:2612.13680](https://arxiv.org/abs/2612.13680):

```bibtex
@ARTICLE{delPino2026b,
  author        = {{del Pino}, Andr{\'e}s and {Mart{\'\i}nez-Garc{\'\i}a}, A.~M. and {Watkins}, L.~L. and
                   {van der Marel}, R.~P. and {Arroyo-Polonio}, J.~M. and {McKinnon}, K.~A. and
                   {Alzate-Trujillo}, J.~A.},
  title         = "{Motions of the Local Group dwarf galaxies with Gaia DR4. Systemic proper motions and internal velocity dispersions}",
  journal       = {Astronomy \& Astrophysics},
  year          = 2026,
  note          = {in press},
  archivePrefix = {arXiv},
  eprint        = {2612.13680}
}
```

Please consider also citing the paper of GetGaia 2.0, the code that selected the member stars,
[del Pino (2026), A&A, in press; arXiv:2611.07227](https://arxiv.org/abs/2611.07227):

```bibtex
@ARTICLE{delPino2026,
  author        = {{del Pino}, Andr{\'e}s},
  title         = "{GetGaia 2.0: Automatic membership and systemic motions of stellar systems with Gaia}",
  journal       = {Astronomy \& Astrophysics},
  year          = 2026,
  note          = {in press},
  archivePrefix = {arXiv},
  eprint        = {2611.07227},
  primaryClass  = {astro-ph.GA}
}
```

This work has made use of data from the European Space Agency (ESA) mission Gaia (https://www.cosmos.esa.int/gaia),
processed by the Gaia Data Processing and Analysis Consortium (DPAC).
