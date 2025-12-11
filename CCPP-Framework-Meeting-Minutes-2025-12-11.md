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

### PRs
 - [Add diagnostic metadata property to constituents object; use existing diagnostic name metadata attribute#695](https://github.com/NCAR/ccpp-framework/pull/695)
   - Needs Courtney to address Steve's comment
 - [Change CODEOWNERS to use teams rather than individuals #701](https://github.com/NCAR/ccpp-framework/pull/701)
   - Need discussion on the specifics of Teams
 - [For discussion: initial configuration of Codee Fortran formatter with examples (src/*.F90) #707](https://github.com/NCAR/ccpp-framework/pull/707)

### Issues
 - [Implement abstract type for NetCDF I/O Issue#697](https://github.com/NCAR/ccpp-framework/issues/697)
 - [Add flexible/extensible constituent properties functionality Issue#698](https://github.com/NCAR/ccpp-framework/issues/698)
 - [Handle xmllint versions that return zero even if validation fails Issue#700](https://github.com/NCAR/ccpp-framework/issues/700)
 - [Adopt a Python formatter and linter for the framework Issue#702](https://github.com/NCAR/ccpp-framework/issues/702)
 - [Adopt a Fortran formatter and static code analyzer for CCPP framework Issue#703](https://github.com/NCAR/ccpp-framework/issues/703)
 - [Modify nested suite expansion to preserve comments Issue#704](https://github.com/NCAR/ccpp-framework/issues/704)
 - [Freeze main branch, update tagging naming conventions and wiki (development workflow) Issue#705](https://github.com/NCAR/ccpp-framework/issues/705)
   - Everything is done, just need to make sure everyone has had a chance to review the [changes to the development guidelines](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow/_compare/7415fbc2a26a4633be19590bda075069857b3507...07ff97feeaab6aa0a705205b59cddd155c8f298c)


### Drafts/On Hold/Waiting for Dustin to return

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


