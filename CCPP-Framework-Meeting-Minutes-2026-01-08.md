## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, 

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Add diagnostic metadata property to constituents object; use existing diagnostic name metadata attribute#695](https://github.com/NCAR/ccpp-framework/pull/695)
   - Has needed approvals, but Dom has a question
 - [Initial configuration of Codee Fortran formatter with examples (src/*.F90) #707](https://github.com/NCAR/ccpp-framework/pull/707)
   - Needs reviews


### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
   - PR Demonstrates test failure, but doesn't fix it yet

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
 - No new issues

## New items for discussion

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

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-12-18)


## Other business

## Meeting notes
- Codee formatter PR (#707)
  - Discussion ongoing
  - Courtney to ping Dustin & Steve to get their feedback on aligning dummy arguments
- Fix offline tool when relative path is supplied (#710)
  - Related: do we need an additional approval from the team that opened the PR? Or is opening the PR an implicit approval?
    - Decided to lower the # of review required to 2 so that the opener’s lab is implicit approval
  - Courtney to merge her branch forward

- Dom: UFS moved to use the develop branch
  - NEPTUNE will need to update the physics first (relative path -> dependencies path change, plus others)
    - Debugging a restart issue

- We'll meet next on 1/8

