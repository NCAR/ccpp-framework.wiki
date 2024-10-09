Reporting to you live from FL1-2198!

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

 - [Add CCPP register phase PR#582](https://github.com/NCAR/ccpp-framework/pull/582)
   - Ready for review!

 - [Add constituent tendency capability PR#584](https://github.com/NCAR/ccpp-framework/pull/584)
   - Newly updated!

 - [capgen host model DDT problem Issue#589](https://github.com/NCAR/ccpp-framework/issues/589)
   - [Added test using a DDT host object to pass information #591](https://github.com/NCAR/ccpp-framework/pull/591)

 - [Amend offline_check_fortran_vs_metadata.py to log what it has checked Issue#592](https://github.com/NCAR/ccpp-framework/issues/592)

 - [Fortran parsing error Issue#593](https://github.com/NCAR/ccpp-framework/issues/593)

 - [Unit conversion bug when variable is used by two different schemes (with different units) Issue#594](https://github.com/NCAR/ccpp-framework/issues/594)
  - Related issue in Prebuild: [Unit conversion bug in ccpp_prebuild.py: variables that are slices of a n+1 dimensional array have wrong allocation #598](https://github.com/NCAR/ccpp-framework/issues/598)
    - Fix for prebuild issue: [Bug fix for unit conversion error in ccpp_prebuild.py (variables that are slices of a n+1 dimensional array have wrong allocation) PR#600](https://github.com/NCAR/ccpp-framework/pull/600)

 - [Enhanced/Expanded Testing Issue#595](https://github.com/NCAR/ccpp-framework/issues/595)

 - [Make full constituents object available via metadata Issue#597](https://github.com/NCAR/ccpp-framework/issues/597)

 - [Bug or not? capgen's metadata parser assigns kind_phys to real variables without a kind definition Issue#599](https://github.com/NCAR/ccpp-framework/issues/599)
   - Conclusion: not a bug, but documentation needs updating (https://github.com/NCAR/ccpp-doc/pull/74)

#### Drafts

 - [DRAFT TO DISCUSS: Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)

 - [Reconciliation from production/RRFS.v1 branch to main #596](https://github.com/NCAR/ccpp-framework/pull/596)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

## New items for discussion

* How to handle schemes that are called multiple times, but with different inputs?
    - One possible solution: syntax like `<scheme name_of_fruit="orange">eat_fruit</scheme>` and `<scheme name_of_fruit="apple">eat_fruit</scheme>`
* Tagging standard names - Haipeng demo

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-10-03)

## Other business

## Meeting notes

**CCPP Framework**

**Standard Names**

**Discussion**
