## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dustin Swales, Jordan Powers, Michael Waxmonsky, Jesse Nusbaumer, RhaeSung Kim, Dom Heinzeller, Cheryl Craig, Courtney Peverley

## GitHub  [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Merged!

 - [Allow different ordering in Fortran scheme and associated metadata #666](https://github.com/NCAR/ccpp-framework/pull/666)
   - Resolves [Argument ordering in Capgen #665](https://github.com/NCAR/ccpp-framework/issues/665)
   - Needs one more approval

### Drafts/On Hold
 - *none*

## New items for discussion
- Time for update to main?
  - Also, one PR to main needs to go back to develop: [Update src/CMakeLists.txt: use modern cmake features to install Fortran modules in the correct place #653](https://github.com/NCAR/ccpp-framework/pull/653)

- Issue backlog/triage
  - [Create unit tests for reading Fortran modules #296](https://github.com/NCAR/ccpp-framework/issues/296)
  - [Create unit tests for comparing metadata headers against Fortran #297](https://github.com/NCAR/ccpp-framework/issues/297)
  - [capgen should keep cap names under 63 characters (12 hours) #337](https://github.com/NCAR/ccpp-framework/issues/337)
  - [New feature: automatically generated python calling modules #345](https://github.com/NCAR/ccpp-framework/issues/345)
    - Related: [Static API: Functional interface for communication between host and CCPP #353](https://github.com/NCAR/ccpp-framework/issues/353)
  - To be continued...


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-07-10)


## Other business


## Meeting notes
- Allow different ordering in Fortran scheme and associated metadata
  - Courtney had a question but her concerns have been assuaged by Dustin & Dom
- May want to revisit branch setup/workflow in the future
  - Especially if testing burden on NOAA’s side goes away
  - Michael K - nice thing about main is that there is a common synchronized point where we’re all running the tests
    - Cheryl: Similarly, fixing bugs when we have asynchronous hashes gets complicated
  - Can also have a faster cadence for updating main
- Merge from develop to main
  - Dustin, Dom, and Courtney to run their respective host models’ tests
- We’ll meet again 08/07 (in person, possibly FL)

**Backlog issues**
- Create unit tests for reading fortran modules (#296) & #297
  - Courtney to take a look at current tests & see if this is covered
  - Michael K to look into code coverage tools
    - Michael W - https://coverage.readthedocs.io/en/7.9.2/ 
- Capgen should keep cap names under 63 characters (#337)
  - Dustin bringing in these changes in upcoming PR (ran into this issue with intel)
- New feature: automatically generated python calling modules (#345)
  - Dom suggests closing it as stale
  - Related issue: #353 (static API) can also be closed

