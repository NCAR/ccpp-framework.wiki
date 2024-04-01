## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [Code management topics](#code-management-topics)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Mike Kavulich, 

## Code management topics

### Clarifying PR merge rules

Two PRs were merged (by me) without being fully tested in the UFS weather model
  - https://github.com/NCAR/ccpp-framework/pull/548
  - https://github.com/NCAR/ccpp-framework/pull/551

This caused some consternation.

We need a written procedure for when PRs should be merged
  - [Current Wiki instructions](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow) are horribly out-of-date, should be updated
  - Ideally, there should be some sort of real indication on a framework PR for when it is actually ready to be merged.
    - Label?
    - Manual comments?
    - Can it be automated somehow?
  - Or, as suggested by Courtney (https://github.com/NCAR/ccpp-framework/issues/553), a develop branch where things go after framework tests pass and PR is approved, and then a main branch subject to a different development process

### Tagging in CCPP framework development workflow
- [Courtney] (related to https://github.com/NCAR/ccpp-framework/issues/553) - how do we approach tagging in CCPP-framework? Some thoughts from meeting with Dustin/Dom/Steve/Courtney:
   - NCAR proposal was to tag all PR commits - too often?
   - only tag when we need them? with strict naming conventions so we can "filter" them out easily from tag list
   - only main branch tagged? develop branch uses hashes?
   - do tags need to (sometimes?) specify the host it's for?
   - when does review happen? develop? and then also main? just main - or would that review be too long?

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [PR 523: Add support to use mpi_f08 MPI module](https://github.com/NCAR/ccpp-framework/pull/523)
   - Merged, MPI now required for code using latest framework
 - [Issue 543: Remove run phase requirement from capgen](https://github.com/NCAR/ccpp-framework/issues/543)
   - PR now open: [Add support for scheme w/o run phase](https://github.com/NCAR/ccpp-framework/pull/548)
   - Merged
 - [Issue 540: ccpp_prebuild: (re-)introduce optional attribute](https://github.com/NCAR/ccpp-framework/issues/540)
 - [Issue 547: Post capgen unification: pylint code](https://github.com/NCAR/ccpp-framework/issues/547)
   - Still a good idea
 - [PR 549: Constituent updates](https://github.com/NCAR/ccpp-framework/pull/549)
   - Needs reviews
 - [Issue 553: Constituent updates](https://github.com/NCAR/ccpp-framework/issues/553)
   - Discussed above

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Issue 26: Units for relative humidity](https://github.com/ESCOMP/CCPPStandardNames/issues/26)
   - Will open PR discussed last week soon
 - [Issue 57: Feedback on the meaning of: sea_ice_area_fraction_of_sea_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/issues/57)
   - Needs some more attention; this has some complicated subtleties
   - How do we balance ideal standard names with their real-world use?
 - [Issue 58: Variable name changing policy and procedures](https://github.com/ESCOMP/CCPPStandardNames/issues/58)
   - Who should we reach out to for adding code owners?
 - [Issue 59: New standard names for land surface variables](https://github.com/ESCOMP/CCPPStandardNames/issues/59)
   - Draft PR: [New sub-section and standard names for land surface variables](https://github.com/ESCOMP/CCPPStandardNames/pull/60)
 - [Issue 61: Clarification regarding _at_interface suffix](https://github.com/ESCOMP/CCPPStandardNames/issues/61)
 - [PR 62: Update Standard Name Rules table for dimensionless units, change variables improperly using "1" to "frac"](https://github.com/ESCOMP/CCPPStandardNames/pull/62)
   - Should we mandate change from "frac" to "fraction"
 - [Issue 63: Dealing with unusual units](https://github.com/ESCOMP/CCPPStandardNames/issues/63)
 - [Issue 64: Need to replace the use of "volumetric" with "volume_fraction" when referring to soil quantities](https://github.com/ESCOMP/CCPPStandardNames/issues/64)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-03-18)

## Other business

## Meeting notes
