## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Jesse Nusbaumer, Courtney Peverley, Soren Rasmussen, RhaeSung Kim

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Add diagnostic metadata property to constituents object; use existing diagnostic name metadata attribute#695](https://github.com/NCAR/ccpp-framework/pull/695)
   - Waiting on Steve's re-review
 - [For discussion: initial configuration of Codee Fortran formatter with examples (src/*.F90) #707](https://github.com/NCAR/ccpp-framework/pull/707)
   - Discussion continues
 - [Handle and test xmllint versions that return a zero exit code even if validation fails #708](https://github.com/NCAR/ccpp-framework/pull/708)
   - Resolves [#700](https://github.com/NCAR/ccpp-framework/issues/700)
   - Waiting on review from Steve
 - [Fix offline tool when relative path is supplied #710](https://github.com/NCAR/ccpp-framework/issues/710)
   - Resolves [#709](https://github.com/NCAR/ccpp-framework/issues/709)
   - Ready to merge?


### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
   - PR Demonstrates test failure, but doesn't fix it yet

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
 - No new issues

## New items for discussion

<!--
- Issue backlog/triage
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-12-11)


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

