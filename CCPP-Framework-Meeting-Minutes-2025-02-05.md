## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Cheryl Craig, Michael Kavulich, Dom Heinzeller, Michael Waxmonsky, Jesse Nusbaumer, RhaeSung Kim, Courtney Peverley

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)

 - [Enable multiple schemes to use the same local name for different variables #621](https://github.com/NCAR/ccpp-framework/issues/621)
   - Any updates?

 - [Constituent index lookup #622](https://github.com/NCAR/ccpp-framework/pull/622)
   - Approved, but looks like Steve was still going to make some changes?

 - [unit testing? Discussion#623](https://github.com/NCAR/ccpp-framework/discussions/623)

 - [MPI interface for CCPP physics schemes Issue#624](https://github.com/NCAR/ccpp-framework/issues/624)

 - [Bugfix for unpromoted ddt-type scalar variables #626](https://github.com/NCAR/ccpp-framework/pull/626)

 - [Capgen in SCM: Bug fix for scheme ordering in non-run phases #629](https://github.com/NCAR/ccpp-framework/pull/629)
   - Merged, surprised this has never caused trouble before!

 - [Allow for multiple instances of local_name in Cap. Issue#630](https://github.com/NCAR/ccpp-framework/issues/630)
   - [Capgen in SCM: Multiple instances of local_name in Group Cap #631](https://github.com/NCAR/ccpp-framework/pull/631)
     - Just one suggestion and one question, otherwise looks ready to go

 - [Sub-cycling not working properly Issue#632](https://github.com/NCAR/ccpp-framework/issues/632), [Suite-part list is wrong Issue#634](https://github.com/NCAR/ccpp-framework/issues/634)
   - [Capgen in SCM: Fix to allow for scheme subcycling. #633](https://github.com/NCAR/ccpp-framework/pull/633)
     - For merge after #631

 - [Add diagnostic_name metadata field Issue#635](https://github.com/NCAR/ccpp-framework/issues/635)

 - [Allow for differing module/file names Issue#636](https://github.com/NCAR/ccpp-framework/issues/636)
   - [Capgen in SCM: Differing source and module name #637](https://github.com/NCAR/ccpp-framework/pull/637)

 - [Update main with develop branch #638](https://github.com/NCAR/ccpp-framework/pull/638)
   - Merged, is testing status okay?

 - [Pass DDT subfields into Group Caps. Issue#639](https://github.com/NCAR/ccpp-framework/issues/639)
   - [Capgen in SCM: DDT subfields into Group Caps #640](https://github.com/NCAR/ccpp-framework/pull/640)

 - [Code Valor: high-impact violation in ccpp_prebuild code generator Issue#641](https://github.com/NCAR/ccpp-framework/issues/641)
   - [ccpp_prebuild.py: remove execute function from common.py, clean files the Python way #642](https://github.com/NCAR/ccpp-framework/pull/642)


#### Drafts

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Continued discussion


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))


 - [add emissions names #86](https://github.com/ESCOMP/CCPPStandardNames/pull/86)
   - Just need one final update from Jerome and then ready to merge.

 - [Second rules update in v1 branch, update names, update write_standard_name_table.py to allow for subsections #87](https://github.com/ESCOMP/CCPPStandardNames/pull/87)
   - Comments addressed, waiting for feedback


## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-01-23)


## Other business

Offer suggestions/comments on development workflow rules:
  - https://docs.google.com/document/d/1iMh_iKsUrB_mOMF6lGkFggG85JV62NFkTjKJboqWvV8/edit?tab=t.0

Mike: I have disabled merge commits since it is too easy to accidentally commit them that way. There have been two changes to develop that were not squashed in the past two months. It's easy enough to re-enable them temporarily when merging in `main`.


## Meeting notes
**CCPP Framework**


**Standard Names**

**Discussion**


