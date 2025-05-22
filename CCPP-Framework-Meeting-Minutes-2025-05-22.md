## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Michael Waxmonsky, RhaeSung Kim, Cheryl Craig, Dom Heinzeller, Dustin Swales, Jordan Powers

## GitHub issues/PRs

## CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Needs conflict resolution, re-review from Courtney

 - [Capgen in SCM: DDT subfields into Group Caps #640](https://github.com/NCAR/ccpp-framework/pull/640)
   - Needs reviews

 - [Detect invalid horizontal dimensions (loop variables) in metadata for host and schemes #659](https://github.com/NCAR/ccpp-framework/pull/659)
   - Fixes [Add check to disallow usage of horizontal_dimension in the run phase #521](https://github.com/NCAR/ccpp-framework/issues/521)
   - Needs reviews


### Drafts/On Hold

## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-05-01)


## Other business


## Meeting notes
**CCPP Framework**
- Testing refactor (#612)
  - Michael working on addressing further review comments
  - Will meet with Courtney on further documentation of what the tests are doing
  - Will also need to be merged up
- Capgen in SCM: DDT subfields into group caps (#640)
  - Dustin to respond to Courtney’s small request, Dom to review after
- Detect invalid horizontal dimensions in metadata for host and schemes (#659)
  - Also fixed tests because we were using the wrong dimensions in some of the tests
  - Turns off block data test because it’s irrelevant and conflicts with dimensioning requirements on host side (will also remove the block data code in separate PR)
  - Always horizontal_dimension on host side
  - Dom will be out of town next week - Michael K, Courtney, and Dustin to review today

**Discussion**
- Dom - had to change CMakeLists testing changes for LLVM compilers in NEPTUNE
  - Would be nice if we could get #612 (refactor) merged soon so we can refactor the current code and avoid conflicts
  - Also changes on ccpp-physics side
    - Will open PR to NCAR/ccpp-physics main branch when he gets back
- We will meet next in 3 weeks (June 12)
