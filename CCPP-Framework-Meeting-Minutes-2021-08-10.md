## Agenda

### New business
- Development of computational performance evaluation testing

### Old business

- GNU-10 compatibility
- Update on standard names
- Transition to capgen.py

## Development of computational performance evaluation testing
- ...

## GNU-10 compatibility
- GNU 10 much stricter w.r.t. argument mismatches, so far we had to add compiler flags to turn them into warnings (bad)
    - `use mpi` or `include mpif.h` don't work w/o these flags; need to use `use mpi_f08`
    - this turns the MPI communicator into a DDT (no longer an integer), does the framework support this w/o a definition of the DDT?
    - Does `use mpi_f08` work with all systems that need to be supported

## Dictionary of standard names
- Rules for standard names PRs https://github.com/ESCOMP/CCPPStandardNames/pull/14 and https://github.com/ESCOMP/CCPPStandardNames/pull/16 merged
- Host model PRs:
    - ccpp-physics: https://github.com/NCAR/ccpp-physics/pull/687 - merged
    - UFS/fv3atm: https://github.com/NOAA-EMC/fv3atm/pull/337 - merged
    - SCM: https://github.com/NCAR/ccpp-scm/pull/269 - not yet merged
- Need to update https://github.com/ESCOMP/CCPPStandardNames/pull/13 based on PR 16 and create follow-up PRs for ccpp-physics, fv3atm, scm

## Transition to capgen.py
- Dom started to update `feature/capgen` from `main` to simplify future work and merge back
- Code now compiles, need to run regression tests, then update main and send updates back to feature/capgen

## Other business
- ...