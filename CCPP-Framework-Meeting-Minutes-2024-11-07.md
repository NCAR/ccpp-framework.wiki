## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, 

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Add constituent tendency capability PR#584](https://github.com/NCAR/ccpp-framework/pull/584)
   - Ready to merge!

 - [capgen host model DDT problem Issue#589](https://github.com/NCAR/ccpp-framework/issues/589)
   - [Added test using a DDT host object to pass information #591](https://github.com/NCAR/ccpp-framework/pull/591)
     - Still waiting on Steve

 - [Unit conversion bug when variable is used by two different schemes (with different units) Issue#594](https://github.com/NCAR/ccpp-framework/issues/594)
   - [Bugfix for auto transforms #604](https://github.com/NCAR/ccpp-framework/pull/604)

 - [Make full constituents object available via metadata Issue#597](https://github.com/NCAR/ccpp-framework/issues/597)

 - [xmllint missing from CI jobs Issue#601](https://github.com/NCAR/ccpp-framework/issues/601)
    - Do we want xmllint to be opt-in or opt-out?
      - Draft PR: https://github.com/NCAR/ccpp-framework/pull/602
      - [xmllint opt-out flag Issue#606](https://github.com/NCAR/ccpp-framework/issues/606)
      - [Add xmllint-ing of SDFs to offline_check_fortran_vs_metadata.py #607](https://github.com/NCAR/ccpp-framework/issues/607)

 - [Bugfix for auto transforms PR#604](https://github.com/NCAR/ccpp-framework/pull/604)
   - Some CI failures, they seem familiar...

 - [Python Support Policy Discussion#605](https://github.com/NCAR/ccpp-framework/discussions/605)

 - [fix errflg variable name in cap #609](https://github.com/NCAR/ccpp-framework/pull/609)
   - Approved, ready to merge?

#### Drafts

 - [DRAFT TO DISCUSS: Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

**Will discuss in detail next week, but review these if interested**

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

 - [What to do if there are two identical quantities from different schemes/processes that need to be kept apart? Issue#79](https://github.com/ESCOMP/CCPPStandardNames/issues/79)

 - [Update StandardNamesRules.rst: add _due_to_planetary_boundary_layer #80](https://github.com/ESCOMP/CCPPStandardNames/pull/80)
   - Fold into ongoing new rules discussion?

 - [air_pressure_at_sea_level or air_pressure_at_mean_sea_level or both? Issue#82](https://github.com/ESCOMP/CCPPStandardNames/issues/82)

 - [Question about correct skin_temperature CCPP name #83](https://github.com/ESCOMP/CCPPStandardNames/issues/83)



## New items for discussion

* Time to update main branch?
  - Mike K can open PR and run UFS WM RTs, will need Navy and CGD to run tests

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-10-24)

* Capgen documentation!
* Standard Names governance update
* Supported units
  - The question has come up again: what units should we support in CCPP framework?
  - https://github.com/NCAR/ccpp-framework/issues/603

## Other business

## Meeting notes


