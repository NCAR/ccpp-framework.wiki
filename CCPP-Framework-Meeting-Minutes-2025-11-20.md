## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Cheryl Craig, RhaeSung Kim, Dustin Swales, Jordan Powers, Courtney Peverley

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Add capability to parse nested suites in capgen #691](https://github.com/NCAR/ccpp-framework/pull/691)
   - Steve provided some changes but introduced some errors
 - [Metadata: relative_path --> dependencies_path #693](https://github.com/NCAR/ccpp-framework/pull/693)
   - Will this need to be brought to main in order to use in UFS?
 - [Create offline way to generate expanded SDF Issue#694](https://github.com/NCAR/ccpp-framework/issues/694)
   - After capgen unification?
 - [Add diagnostic metadata property to constituents object; use existing diagnostic name metadata attribute#695](https://github.com/NCAR/ccpp-framework/pull/695)
   - Needs review


### Drafts/On Hold/Waiting for Dustin to return

 - [Capgen performance when using many suites Issue#688](https://github.com/NCAR/ccpp-framework/issues/688)

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
   - PR Demonstrates test failure, but doesn't fix it yet

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
 - No new issues

## New items for discussion

 - Dustin is back!
 - Re-schedule "Very special in-person CCPP Framework meeting"
   - For SCM discussion
<!--
- Issue backlog/triage
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-11-06)


## Other business

## Meeting notes
- Nested suites PR (#691)
  - Steve has suggestion for SIMA’s need to generate the expanded suite before calling capgen - Courtney to try
    - Might not need #694
  - Dom encountering errors with Steve’s changes
- Rename relative_path to dependencies_path (#693)
  - Develop probably needs to be merged to main after
- Diagnostic metadata property to constituents object (#695)
  - Needs review from Dom
- Capgen performance issues
  - Hopeful fix is to combine all the arguments from the host to group cap(s) into a DDT and pass that in to the group cap
  - Dustin ran into some snags before the shutdown with passing around DDTs instead of individual fields - Courtney to take a look
    - Related to #690
- Perhaps remove Michael W from code owners (no longer on the project)?
  - Courtney to check with him and open a PR to update the CodeOwners file
    - Or possibly just keep him to the test/ directory?



- Plans for longer meeting (partially in-person) to discuss SCM work; enhancements
  - Week after Thanksgiving
  - Courtney, Dom, Dustin, Steve to meet on that Monday as well


