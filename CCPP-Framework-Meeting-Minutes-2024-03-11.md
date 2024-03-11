## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Mike Kavulich, 

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [**PR 546: Merge feature/capgen into main as of 2024-03-08**](https://github.com/NCAR/ccpp-framework/pull/546)
   - Exciting!
 - [PR 523: Add support to use mpi_f08 MPI module](https://github.com/NCAR/ccpp-framework/pull/523)
   - Not ready to merge, still needs regression testing
 - [Issue 534: Change constituent properties parsed from standard name?](https://github.com/NCAR/ccpp-framework/issues/534), [Issue 535: Determine supported units](https://github.com/NCAR/ccpp-framework/issues/535), [Issue 537: CCPP Framework Updates for v7.0.0 release](https://github.com/NCAR/ccpp-framework/issues/537)
   - These are follow-up issues from last meeting's discussion, please provide feedback
 - [Issue 540: ccpp_prebuild: (re-)introduce optional attribute](https://github.com/NCAR/ccpp-framework/issues/540)
 - Updates to tech doc: [Issue 541](https://github.com/NCAR/ccpp-framework/issues/541), [Issue 544](https://github.com/NCAR/ccpp-framework/issues/544)
   - Added to [ccpp-doc issue](https://github.com/NCAR/ccpp-doc/issues/71) as well
 - [Issue 543: Remove run phase requirement from capgen](https://github.com/NCAR/ccpp-framework/issues/543)
 - [Issue 545: Follow up on formatting discussions](https://github.com/NCAR/ccpp-framework/issues/545)
 - [Issue 547: Post capgen unification: pylint code](https://github.com/NCAR/ccpp-framework/issues/547)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
https://github.com/ESCOMP/CCPPStandardNames/issues/26
 - [PR 56: Add new standard names from NCAR idealized physics schemes](https://github.com/ESCOMP/CCPPStandardNames/pull/56)
   - Needs approval from Grant
 - [Issue 57: Feedback on the meaning of: sea_ice_area_fraction_of_sea_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/issues/57)
   - Some proposal for standard name change

## New items for discussion

### Standard names
- Should units control what kind of mixing ratio (volume, mass, number concentration)  it is as opposed to the standard name?
- How should moist/dry/wet mixing ratio property be set?  How can we make sure this works properly with variable standard names?  Currently this property is set based off the standard name itself, although the actual names being used are out-of-date: https://github.com/peverwhee/ccpp-framework/blob/add_const_interface/src/ccpp_constituent_prop_mod.F90#L421
- Should moist/dry/wet be controlled by standard name, or by metadata property [like "advected"] (which the constituents property object is carrying around anyways)?  Also should there not be a default value (to make sure the property is always set)?
- What units do we want to support for unit conversion?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-02-26)

## Other business

## Meeting notes
