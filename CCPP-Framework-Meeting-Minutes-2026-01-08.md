## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Dustin Swales, Cheryl Craig, RhaeSung Kim, Jordan Powers, Coutney Peverley, Jesse Nusbaumer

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

- Diagnostic metadata (#695)
  - Courtney to remove hardcoded standard name length limit and potentially ping Dom for re-review
- Codee fortran (#707)
  - Needs review from everyone
- New test to demonstrate GNU failure (#689)
  - Test will pass when fix is in - fix TBD
  - Courtney to reach out to Steve for design help with passing parent DDTs into the suite caps
- Dom has [physics PR](https://github.com/NCAR/ccpp-physics/pull/1187)
  - Wraps MPI broadcast (mpiutil.F90)
  - Error handling is complicated - passing error flag & message all the way down and then do an if after the broadcast (OR use CHECKMPI)
    - Aborting in scheme might not abort all other components
    - Walking back also gives you a trace of your error (though compilers can do this now)
    - Perhaps we should fix ALL non-compliant code first (“stop”s in ccpp-physics, f77 files, etc) - Michael to add that to the DTC group meeting agenda (perhaps someone can work on this)
      - Dom - maybe a hackathon to get some of these through all at once (the PR pipeline is really slow asynchronously right now)


