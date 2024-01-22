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
 - [PR 519: ccpp_prebuild.py: add support for chunked arrays](https://github.com/NCAR/ccpp-framework/pull/519)
   - Ready to merge after Courtney reviews?
   - Associated issue; [Issue 520: ccpp_prebuild.py: add capability to use chunks of contiguous arrays in the run phase](https://github.com/NCAR/ccpp-framework/issues/520)
 - [Issue 521: Add check to disallow usage of horizontal_dimension in the run phase](https://github.com/NCAR/ccpp-framework/issues/521)
   - Needed further discussion within capgen group, updates?
 - [PR 523: Add support to use mpi_f08 MPI module](https://github.com/NCAR/ccpp-framework/pull/523)
 - Need PR for https://github.com/climbfuji/ccpp-framework/tree/feature/dummy_allocate_inactive
   - Part of the conditionally-allocated array PRs for -check all NCO requirement (https://github.com/NOAA-EMC/fv3atm/pull/767)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [PR 56: Add new standard names from NCAR idealized physics schemes](https://github.com/ESCOMP/CCPPStandardNames/pull/56)
   - Needs approval from Mike, Grant
 - [Issue 57: Feedback on the meaning of: sea_ice_area_fraction_of_sea_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/issues/57)
   - Some proposal for standard name change

## New items for discussion
 - Failing CI tests
   - Appears to be a capgen test that is failing on the main branch: https://github.com/NCAR/ccpp-framework/actions/runs/7494120637/job/20401325581
 - Proposal for adding new metadata header property for getting constituent number at runtime [Courtney]
 - Long-term plan for prebuild testing in capgen (including SCM testing)? [Michael W]
 - Timelines for PR reviews
   - 1 week from initial review, code manager will send out reminder
   - Ways to track review requests centrally?
     - SRW uses a GitHub project: https://github.com/orgs/ufs-community/projects/38/views/1

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-01-08)

## Other business

## Meeting notes
