## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Jesse Nusbaumer, Dom Heinzeller, Jordan Powers, Dustin Swales, RhaeSung Kim, Cheryl Craig, Soren Rasmussen, Courtney Peverley

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)


 - [Add capability to add new kind definitions to capgen #713](https://github.com/NCAR/ccpp-framework/pull/713)
   - Superseded by [Allow declaration of a scheme-dependent kind #719](https://github.com/NCAR/ccpp-framework/pull/719)?
 - [Check (but not fix) Fortran format in GitHub actions#717](https://github.com/NCAR/ccpp-framework/pull/717)
   - Needs review from SIMA side

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
   - PR Demonstrates test failure, but doesn't fix it yet
 - [DRAFT FOR DOM: Feature/capgen_for_fuji #718](https://github.com/NCAR/ccpp-framework/pull/718)

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
 - No new issues, PRs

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

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-01-22)


## Other business

## Meeting notes
- Steve’s new kinds PR (#719) needs a review from everyone
  - Cheryl will review by confirming it fixes her problem
  - #713 now closed (Jesse’s original implementation)
- Check (but not fix) Fortran format in GitHub actions #717
  - Michael K and Courtney to review

- Draft PR on ddts (gnu failure)
  - Keeping it open so we can bring in the test with the fix
  - Courtney still working on the fix, got some feedback from Steve, Dom, Dustin this week on how to proceed
- DRAFT FOR DOM (#718)
  - Contains Dustin’s mods to get things to work in the SCM, Dom can start getting it into NEPTUNE
  - Contains some hacks as well

Backlog triage
- Metadata to indicate input data source (#413)
  - SIMA has a workaround on the host side
  - Dom has concerns about the complexity
  - Michael closing as “won’t fix”
- Add optional metadata fields for constituent implementation (#461)
  - Still needed on SIMA side, but unclear of design
- Add new errmsg length constant to ccpp_kinds (#466)
  - Want to use a parameter instead of just hardcoding to 512
  - Maybe instead we just need a check in the metadata parser to prevent specifying the length (of errmsg) in a scheme
    - That’s what we’ll do - Mike closing this one and we’ll open a new issue
- Need plan for implementing time-split and process split physics in capgen (#467)
  - Dustin: Grant has a PR to move to process split (applying tendencies) - still desired
  - Mike added “post-capgen-unification” label
- Update capgen testing #471
  - Closing due to Dom’s Codee work and Michael W’s testing refactor


