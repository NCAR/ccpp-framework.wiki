## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Michael Kavulich, 

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - [PR 463: Support multiple concurrent instances per MPI task](https://github.com/NCAR/ccpp-framework/pull/463)
   - We need to define the size of the "initialized" array in the prebuild config, This is on Mike's to-do list
     - Initial version: https://github.com/mkavulich/ccpp-framework/tree/jm-pr-multiple-instances-of-ccpp-physics
     - Mike will move variable addition to CCPP config file
 - [PR 467: Need plan for implementing process and time-split physics in capgen](https://github.com/NCAR/ccpp-framework/issues/467)
 - [PR 468: Constituent updates](https://github.com/NCAR/ccpp-framework/pull/468)
   - Add Dustin as a code reviewer, and as an added CODEOWNER
   - Add Jesse as a code reviewer as well

### Standard names
 - [Issue 36: Non-universal definition of specific humidity](https://github.com/ESCOMP/CCPPStandardNames/issues/36)
 - [PR 37: Add new cloud standard name rule, and update cloud_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/pull/37)
   - Related to discussion item from last week
   - Needs review
## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-05-01)

 - Further discussion on the use of https://github.com/ESCOMP/PhysicalConstantsDictionary? Should we be using this to unify across schemes/hosts?
   - Vijay contacted Louisa and asked if DTC should support this effort, Louisa said no
   - Soo Chen from NRL gave briefing to CCPP-physics code management group
   - Going forward, we will kick this can down the road until a group can step up to adopt the effort
 - Related to Jesse's questions, he will open an issue specific to the question of gravitational acceleration as a constant in the standard names

## Other business

### Notes

