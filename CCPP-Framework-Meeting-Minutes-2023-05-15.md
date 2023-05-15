## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Michael Kavulich, Dom, Grant, Cheryl, Jesse, Jordan, Courtney

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - [PR 463: Support multiple concurrent instances per MPI task](https://github.com/NCAR/ccpp-framework/pull/463)
   - Appears to be ready for merge, any other action needed?
     - We need to define the size of the "initialized" array in the prebuild config, Mike will add to his to-do list.
 - [PR 467: Need plan for implementing process and time-split physics in capgen](https://github.com/NCAR/ccpp-framework/issues/467)

### Standard names
 - [Issue 33: Add check_xml_unique Github Action](https://github.com/ESCOMP/CCPPStandardNames/issues/33)
   - Addressed by [PR 34: Add GitHub Actions CI for pull requests](https://github.com/ESCOMP/CCPPStandardNames/pull/34)
 - [PR 35: Add new 'precipitation' standard name rule](https://github.com/ESCOMP/CCPPStandardNames/pull/35)
   - Waiting on Cheryl to approve minor changes
 - [Issue 36: Non-universal definition of specific humidity](https://github.com/ESCOMP/CCPPStandardNames/issues/36)

## New items for discussion

From Jesse:

 - New proposed standard name rule:
   - _Unless stated otherwise, the word "cloud" refers to all cloud types (e.g. "cloud_area_fraction" includes ice and liquid clouds, as well as stratiform and convective clouds)._
   - UFS current definition of cloud fraction does *not* correspond to this
   - The change in the standard names should be uncontroversial
   - If we use terms "stratiform" and "convective", we need to ensure that these terms are properly defined.
   - Jesse will open PR, if further discussion is needed we can have it there
 - What's the deal with https://github.com/ESCOMP/PhysicalConstantsDictionary? Should we be using this to unify across schemes/hosts?
   - We will have further discussion next week; Jesse will follow up with Ligia as well.

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-05-01)

## Other business

### Notes

Will meet next week in advance of Memorial Day. Cheers everyone!
