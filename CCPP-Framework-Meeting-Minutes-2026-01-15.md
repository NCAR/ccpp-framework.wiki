## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Jesse Nusbaumer, Courtney Peverley, Dustin Swales, RhaeSung Kim, Cheryl Craig, Jordan Powers

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Add diagnostic metadata property to constituents object; use existing diagnostic name metadata attribute#695](https://github.com/NCAR/ccpp-framework/pull/695)
   - Merged
 - [Initial configuration of Codee Fortran formatter with examples (src/*.F90) #707](https://github.com/NCAR/ccpp-framework/pull/707)
   - Approved, needs merge conflict

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
   - PR Demonstrates test failure, but doesn't fix it yet

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
 - No new issues

## New items for discussion

- Tag up on CCPP abort/MPI topic
  - Dom's [physics PR](https://github.com/NCAR/ccpp-physics/pull/1187)

- Issue backlog/triage
  - Skipped any issues that have "post-capgen unification" label...we should review those at the appropriate time
  - [Metadata to indicate input data source #413](https://github.com/NCAR/ccpp-framework/issues/413)
  - [Add optional metadata fields for constituent implementation #461](https://github.com/NCAR/ccpp-framework/issues/461)
  - [Add new errmsg length constant to ccpp_kinds #466](https://github.com/NCAR/ccpp-framework/issues/466)
  - [Need plan for implementing process and time-split physics in capgen #467](https://github.com/NCAR/ccpp-framework/issues/467)
    - Still relevant?
  - [Update capgen testing #471](https://github.com/NCAR/ccpp-framework/issues/471)
    - Completed by [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)?


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-01-08)


## Other business

## Meeting notes
SHORT MEETING!
- Jesse will soon open a PR to add support for new kinds (including use statement)
  - Use case: PUMAS (pumas_r8)
- Courtney working on parent DDT passing (picking Steve’s brain, hoping to get simple usage working and pass it off to Dustin to work on variable transforms, etc)

