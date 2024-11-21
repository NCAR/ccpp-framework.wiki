## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Courtney Peverley

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [capgen host model DDT problem Issue#589](https://github.com/NCAR/ccpp-framework/issues/589)
   - [Added test using a DDT host object to pass information #591](https://github.com/NCAR/ccpp-framework/pull/591)
     - Ready to merge

 - [xmllint opt-out flag Issue#606](https://github.com/NCAR/ccpp-framework/issues/606)
      - [Add xmllint-ing of SDFs to offline_check_fortran_vs_metadata.py #607](https://github.com/NCAR/ccpp-framework/issues/607)

 - [Python Support Policy Discussion#605](https://github.com/NCAR/ccpp-framework/discussions/605)

 - [Update CMakeLists.txt: set minimum cmake version to 3.18 #611](https://github.com/NCAR/ccpp-framework/pull/611)
   - Ready to merge

 - [Remove default "dry" mixing ratio from constituent object "instantiate" Issue#613](https://github.com/NCAR/ccpp-framework/issues/613)

 - [Update main with latest commits from develop #614](https://github.com/NCAR/ccpp-framework/pull/614)
   - It occurs to me that doing PRs this way will be a moving target; will close this PR and open a dedicated branch that is a copy of current `main`

#### Drafts

 - [DRAFT TO DISCUSS: Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)

 - [Testing refactor](https://github.com/NCAR/ccpp-framework/pull/612)


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

 - [What to do if there are two identical quantities from different schemes/processes that need to be kept apart? Issue#79](https://github.com/ESCOMP/CCPPStandardNames/issues/79)

 - [Update StandardNamesRules.rst: add _due_to_planetary_boundary_layer #80](https://github.com/ESCOMP/CCPPStandardNames/pull/80)
   - Update to `_due_to_PBL_processes`?

 - [Add/modify skin temperature at surface variables. #84](https://github.com/ESCOMP/CCPPStandardNames/pull/84)

 - [First rules update in v1 branch, fix misspelled standard names #85](https://github.com/ESCOMP/CCPPStandardNames/pull/85)



## New items for discussion

* How to handle commits directly to `main`
  - Mandate an equivalent PR to `develop`?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-11-07)


## Other business

## Meeting notes
**Standard Names**
- Michael’s stdname PR #85
  - Courtney and/or Jesse to review

**Discussion**
- Handling merge commits directly to main
  - OK for this one, but will need to discuss the "rules" for this (especially if it becomes a pattern)

