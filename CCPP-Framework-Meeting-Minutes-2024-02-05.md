## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Dustin Swales, Ligia Bernardet, Lulin Xue, Courtney Peverley, Michael Waxmonsky, Matthew Dawson, Jesse Nusbaumer, Dom Heinzeller

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

- #526: Add optional attribute to capgen/prebuild
    - Two proposed solutions, one for capgen and prebuild; this issue is for capgen
    - Reintroduce optional attribute for CCPP physics schemes
    - Schemes test for presence of argument if variable is declared optional in metadata
    - Scheme metadata must have optional if (any) host model uses active other than default (`.true.`)
- #527: Add tests for optional attribute
- #528: Fortran 2008 MPI interface for CCPP framework and CCPP (UFS) physics
    - Incompatibility of MPI communicator type (integer for old MPI, `MPI_Comm` for MPI F08)

- #525 (merged):

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

## New items for discussion

## Updates from last time

## Other business

## Meeting notes

Attendees: 

Framework PRs/Issues/Discussion:
