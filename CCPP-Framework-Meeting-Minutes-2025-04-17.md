## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Jesse Nusbaumer, Michael Waxmonsky, Dom Heinzeller, Dustin Swales, Cheryl Craig, Soren Rasmussen.

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)
   - Replaced by [Support equivalent and identical units in capgen and ccpp-prebuild #656](https://github.com/NCAR/ccpp-framework/pull/656)
   - Mike K started a review, needs one more
     - Dustin has volunteered.
     - Also need to make sure that Courtney's request on the previous PR is addressed in the new one.

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Ready for review 🎉
     - Couple of additional things Michael W. wanted to add, but stopped here so that the PR doesn't get too big.
     - There are a few changes to the CMake build process, but otherwise all of the changes should be solely in the testing code.

 - [Allow for differing module/file names Issue#636](https://github.com/NCAR/ccpp-framework/issues/636)
     - [New implementation of differing module name #646](https://github.com/NCAR/ccpp-framework/pull/646)
       - Steve requested a re-review from Dustin
       - PR #640 needs to be updated with this change once it is approved/merged.

 - [Update src/CMakeLists.txt: use modern cmake features to install Fortran modules in the correct place #653](https://github.com/NCAR/ccpp-framework/pull/653)
   - Merged, cherry-pick to develop needs one more approval: [Update develop from main 2025/04/16 #657](https://github.com/NCAR/ccpp-framework/pull/657)
   - If CI/CD tests pass will likely be good enough to merge.

 - [Schemes that appear multiple times in an SDF #655](https://github.com/NCAR/ccpp-framework/discussions/655)
   - Resolved?
   - The answer appears to be Yes!

#### Drafts/On Hold

 - [Capgen in SCM: DDT subfields into Group Caps #640](https://github.com/NCAR/ccpp-framework/pull/640)
   - Waiting for #646

 - [DEBUG refinements #652](https://github.com/NCAR/ccpp-framework/pull/652)
   - Resolves 3 issues
     - [Case sensitivity for standard_names in Capgen #649](https://github.com/NCAR/ccpp-framework/issues/649)
     - [Allow for numerical dimensions in DEBUG mode #650](https://github.com/NCAR/ccpp-framework/issues/650)
     - [Remove debug checking for certain variables. #651](https://github.com/NCAR/ccpp-framework/issues/651)
   - Steve offered a suggestion for rules update
     - Michael K. volunteered to add it to the official rules.

 - Michael W. question:  What is the desire of holding on to the CCPP-framework command line interfaces?  It does cause complexity in the testing system.
   - Dom Heinzeller - I believe the original goal was to help build systems query aspects of the CCPP caps before compilation time.  However, one could imagine that CMake could handle a lot of those issues.  Then again the command line interface doesn't appear to be a major burden.
   -  Michael W. - I could also go either way, although I am partial to pulling it out.
   -  Michael K. - Is this documented anywhere, or is this just legacy code?
   -  Also questions on what the `Datatable` is used for.  Dustin will reach out to Steve to get his input.

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

 - [[release/v1] Third major update in v1 branch: update with changes from main, substitute abbreviations, include base name definitions #104](https://github.com/ESCOMP/ESMStandardNames/pull/104)
   - Needs second review
   

## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-04-03)


## Other business


## Meeting notes
**CCPP Framework**


**Standard Names**


**Discussion**
