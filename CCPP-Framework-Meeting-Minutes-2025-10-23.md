## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Jordan Powers, Courtney Peverley, RhaeSung Kim

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - Follow up on [#684](https://github.com/NCAR/ccpp-framework/pull/684); there are many bare `use` statements in the CCPP physics code (e.g. [cires_ugwpv1_module.F90](https://github.com/NCAR/ccpp-physics/blob/main/physics/GWD/cires_ugwpv1_module.F90#L153), [satmedmfvdif.F](https://github.com/NCAR/ccpp-physics/blob/main/physics/PBL/SATMEDMF/satmedmfvdif.F#L7), many others), do we change the rule and then update physics?

 - [Improve parsing of Fortran array specifications #687](https://github.com/NCAR/ccpp-framework/pull/687)
   - Needs an update to top of develop

 - [Capgen performance when using many suites Issue#688](https://github.com/NCAR/ccpp-framework/issues/688)

 - [Add capability to parse nested suites in capgen #691](https://github.com/NCAR/ccpp-framework/pull/691)
   - Needs reviews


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

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-10-09)


## Other business

## Meeting notes
- Bare use statements rule
  - Navy is using [Codee](https://open-catalog.codee.com/) to reformat/analyze fortran code
    - PWR069 will flag all naked use statements; don’t need to manually fix these
    - Courtney to reach out to Brian Vanderwende to see if there is any plan to get/use Codee
  - Should also fix pylint warnings in the framework
    - Michael to open an issue if there isn’t one already
  - Michael to make PR to update the rules & then we’ll fix existing naked use statements via Codee in the future
- Parsing of Fortran array specifications (#687)
  - Steve needs to address merge conflicts; then can merge
- Capgen performance when using many suites (#688)
  - Will discuss when Dustin returns
- Nested suites (#691)
  - Michael K reviewed & Dom responded
    - Dom to remove redundant check & add doctest Michael requested
  - Courtney to review
  - Michael K to ask Grant to review as well
- Pass parent DDT (related to #689)
  - Dustin was working on this when he got furloughed

- we will keep the meeting on for next week in case Dustin returns (otherwise, we'll cancel)