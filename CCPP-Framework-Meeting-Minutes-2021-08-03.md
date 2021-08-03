## Agenda

- Consolidation of MYNN versions
- GNU-10 compatibility
- Update on standard names
- Transition to capgen.py
- Other business

## Consolidation of MYNN versions
- Lessons learned?
- ...

## GNU-10 compatibility
- GNU 10 much stricter w.r.t. argument mismatches, so far we had to add compiler flags to turn them into warnings (bad)
    - `use mpi` or `include mpif.h` don't work w/o these flags; need to use `use mpi_f08`
    - this turns the MPI communicator into a DDT (no longer an integer), does the framework support this w/o a definition of the DDT?
    - **To do**: CESM team to explore if `use mpi_f08` works in all the supported compilers.

## Dictionary of standard names
- Original "rules for standard names" PR https://github.com/ESCOMP/CCPPStandardNames/pull/14 merged last week
- Host model PRs:
    - ccpp-physics: https://github.com/NCAR/ccpp-physics/pull/687 - merged last week
    - UFS/fv3atm: https://github.com/NOAA-EMC/fv3atm/pull/337 - merged last week
    - SCM: https://github.com/NCAR/ccpp-scm/pull/269 - not yet merged
- Update of "rules for standard names" in PR https://github.com/ESCOMP/CCPPStandardNames/pull/16 - ready to merge?
- Then need to update https://github.com/ESCOMP/CCPPStandardNames/pull/13 and create follow-up PRs for ccpp-physics, fv3atm, scm

## Transition to capgen.py
- Dom started to update `feature/capgen` from `main` to simplify future work and merge back

## Other business
- ...