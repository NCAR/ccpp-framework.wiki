## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Michael Kavulich, Matt, Jesse, Courtney, Lulin, Grant, Jordan

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - [PR 463: Support multiple concurrent instances per MPI task](https://github.com/NCAR/ccpp-framework/pull/463)
   - We need to define the size of the "initialized" array in the prebuild config, This is on Mike's to-do list
     - Initial version: https://github.com/mkavulich/ccpp-framework/tree/jm-pr-multiple-instances-of-ccpp-physics
     - It doesn't appear possible to draw this from the CCPP config file
   - Steve still has question from his non-approval comment: "Can the CCPP governance committee please issue a statement on this requirement 

Discussion: We don't want to put this in as a "requirement", but we don't want to stand in the Navy's way. Dustin is working on making Ozone etc compatible with Navy's model of statelessness.

and get it into documentation somewhere?"
 - [PR 468: Constituent updates](https://github.com/NCAR/ccpp-framework/pull/468)
   - Still needs review
   - Needs 

### Standard names
 - [Issue 36: Non-universal definition of specific humidity](https://github.com/ESCOMP/CCPPStandardNames/issues/36)
 - [PR 37: Add new cloud standard name rule, and update cloud_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/pull/37)
   - Related to discussion item from last week
   - Needs review
 - [PR 38: Rename specific_humidity](https://github.com/ESCOMP/CCPPStandardNames/pull/38)
 - [Issue 39: gravity and the "coordinates" section](https://github.com/ESCOMP/CCPPStandardNames/issues/39)
## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-05-23)

## Other business

GIANT hackathon (aerosol/chemistry interface)
  - How should CCPP participate?
  - GIANT wants participants to be the prescribers of how/why things are done.
    - Pairing people together outside of their interested group to try to identify and tackle the problems involved

### Notes

