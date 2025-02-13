## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Michael Waxmonsky, Jordan Powers, Brian Dobbins, Cheryl Craig, RhasSung Kim, Courtney Peverley, Dom Heinzeller, Soren Rasmussen

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)

 - [Enable multiple schemes to use the same local name for different variables #621](https://github.com/NCAR/ccpp-framework/issues/621)
   - Any updates?

 - [Constituent index lookup #622](https://github.com/NCAR/ccpp-framework/pull/622)
   - Approved, but still unresolved comments.

 - [Sub-cycling not working properly Issue#632](https://github.com/NCAR/ccpp-framework/issues/632), [Suite-part list is wrong Issue#634](https://github.com/NCAR/ccpp-framework/issues/634)
   - [Capgen in SCM: Fix to allow for scheme subcycling. #633](https://github.com/NCAR/ccpp-framework/pull/633)
     - Ready for review!

 - [Allow for differing module/file names Issue#636](https://github.com/NCAR/ccpp-framework/issues/636)
   - [Capgen in SCM: Differing source and module name #637](https://github.com/NCAR/ccpp-framework/pull/637)
     - Approved, but needs updates. Did anyone else want to review?


#### Drafts

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Continued updates and discussion

 - [Capgen in SCM: DDT subfields into Group Caps #640](https://github.com/NCAR/ccpp-framework/pull/640)



### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))


 - [add emissions names #86](https://github.com/ESCOMP/CCPPStandardNames/pull/86)
   - Merged.

 - [Second rules update in v1 branch, update names, update write_standard_name_table.py to allow for subsections #87](https://github.com/ESCOMP/CCPPStandardNames/pull/87)
   - Still need some discussion


## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-02-05)


## Other business

Brian Dobbins has started testing the Intel compiler limit problem, and will be attending the beginning of the meeting, so it might be good to discuss this issue first if possible.

Updated branch rules:

 - For `main`, Added "Dismiss stale pull request approvals when new commits are pushed" and increased number of required reviews to 3 (to match number of regtests)
 - For `develop`, Added "Require linear history" (which prevents merge commits to that branch specifically). This allows me to re-enable merge commits as an option, but creates a potentially confusing message on PRs where merge commit is the default.

Offer suggestions/comments on development workflow rules:
  - Latest updates were applied: https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow
  - New comments and suggestions here: https://docs.google.com/document/d/1iMh_iKsUrB_mOMF6lGkFggG85JV62NFkTjKJboqWvV8/edit?tab=t.0


## Meeting notes
**CCPP Framework**
- #633 and #637 are ready for review!
- Michael W to open issue for bug in comparing fortran vs metadata local names for host variables

**Standard Names**
- Michael K to rename to ESMStandardNames TODAY!

**Discussion**
- >255 arguments issue with intel
  - It’s not a hard limit on arguments, but a hard limit on “specification expressions”
    - E.g. array bounds
  - Documentation [here](https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2025-0/specification-expressions.html)
  - Brian D wants more info on what’s causing the problem for Dustin, maybe an example
  - Soren: Dustin’s example wouldn’t work even after messing with flags a bit
    - ccpp_SCM_GFS_v17_p8_ugwpv1
  - Are we explicitly passing array bounds? If so, that’s likely the problem
  - Dom - need to subset chunks of array for things like radiation
    - Need to know if capgen is subsetting at the group level or scheme level
    - Courtney to look into how capgen handles this/get the example from Dustin/Soren
  - [Brian’s analysis of physics meta data](https://docs.google.com/spreadsheets/d/10VE2ta8SJSlmZ0EcfeI55hLYUs6KSIj6YoT1NEA6eXU/edit?gid=1496939974#gid=1496939974)
- Next week’s meeting will be in-person in the Mesa Lab for those in the area


