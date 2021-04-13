## Agenda

- `capgen.py` progress
- Transition to `capgen.py`
- Process for creating a master cross-lab standard name resource
    - Do we want to have standard name aliases? What to do about wind?
- Other business
    - Cancel 2021-05-04 meeting?

## capgen.py process
- Dom created a few issues when using Julie's version of the parser
    - Fortran parser must report error in dimension string correctly (https://github.com/NCAR/ccpp-framework/issues/362) - not urgent
    - Fortran/metadata comparison incorrectly reporting bug when comparing Fortran variable declarations and metadata for derived types (https://github.com/NCAR/ccpp-framework/issues/360) - slightly more important to fix
    - Fortran parser not recognizing nested subroutines/functions (https://github.com/NCAR/ccpp-framework/issues/359) - slightly more important to fix

## Transition to `capgen.py`
- Dom is working on the PR that fixes issues with dimensions, intents etc using Julie's version of the parser
    - https://github.com/NCAR/ccpp-physics/pull/611/

## Process for creating a master cross-lab standard name resource

## Other business
- Chemistry in UFS prototype 7 (one of the candidates for GFS v17) requires calling chemistry between physics
    - As usual this is urgent and cannot wait for the capgen transition
    - Need to split `physics` group into `surface_physics` and `atmosphere_physics` (after `GFS_surface_generic_post`)
    - Need to introduce persistent `GFS_suite_interstitial` DDT and move interstitial variables over from `GFS_interstitial` DDT, as few as possible (to reduce memory footprint)
    - currently bruteforce approach, move everything: https://github.com/NCAR/ccpp-physics/pull/615 (includes two other PRs for easier merging later on)
