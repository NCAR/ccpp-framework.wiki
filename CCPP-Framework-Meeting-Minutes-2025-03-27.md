## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Michael Waxmonsky, RhaeSung Kim, Jordan Powers, Soren Rasmussen, Cheryl Craig, Jesse Nusbaumer, Courtney Peverley

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)
   - On the back-burner

 - [Allow for differing module/file names Issue#636](https://github.com/NCAR/ccpp-framework/issues/636)
   - ~~[Capgen in SCM: Differing source and module name #637](https://github.com/NCAR/ccpp-framework/pull/637)~~
     - Closed in favor of: [New implementation of differing module name #646](https://github.com/NCAR/ccpp-framework/pull/646)
       - Needs an update from Steve

 - [Host metadata file not flagging mis-named variables Issue#648](https://github.com/NCAR/ccpp-framework/issues/648)
   - Will close as non-issue

 - [DEBUG refinements #652](https://github.com/NCAR/ccpp-framework/pull/652)
   - Resolves 3 issues
     - [Case sensitivity for standard_names in Capgen #649](https://github.com/NCAR/ccpp-framework/issues/649)
     - [Allow for numerical dimensions in DEBUG mode #650](https://github.com/NCAR/ccpp-framework/issues/650)
     - [Remove debug checking for certain variables. #651](https://github.com/NCAR/ccpp-framework/issues/651)
   - Dom reviewed, did not technically approve

 - [Update src/CMakeLists.txt: use modern cmake features to install Fortran modules in the correct place #653](https://github.com/NCAR/ccpp-framework/pull/653)
   - Needs review from SIMA

#### Drafts

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Any updates?

 - [Capgen in SCM: DDT subfields into Group Caps #640](https://github.com/NCAR/ccpp-framework/pull/640)
   - Ready for review?



### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

 - [[release/v1] Third major update in v1 branch: update with changes from main, substitute abbreviations, include base name definitions #104](https://github.com/ESCOMP/ESMStandardNames/pull/104)
 - [Cherry-picked from V1 branch: fix misspellings in Standard Names #106](https://github.com/ESCOMP/ESMStandardNames/pull/106)


## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-02-27)


## Other business


## Meeting notes
**CCPP Framework**
- New implementation of different module name (#646)
  - Needs additional review from Michael K and Courtney
  - Needs to be merged up as well
- Host metadata file not flagging mis-named variables (#648)
  - Michael closed issue
- DEBUG refinements (#652)
  - Resolves #649, #650, #651
  - Needs reviews from all parties
- Update CMakeList.txt to use modern cmake features (#653)
  - Needs SIMA review (Michael W) & Dustin re-review
- Testing refactor (#612)
  - no updates
- DDT subfields in group caps (#640)
  - Waiting for other PRs to be merged

**Standard Names**
- Michael K caught spelling errors (#106)
  - Used build-in vim spell-checker, probably not a way to easily automate since the spell checker will be tripped up by field-specific terms and proper names
  - Michael W suggests maybe https://github.com/barrust/pyspellchecker

**Discussion**
- Will have normal CCPP framework meeting next week (not just standard names)