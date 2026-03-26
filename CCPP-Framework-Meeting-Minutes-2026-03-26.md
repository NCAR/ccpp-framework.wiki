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

 - [Add threading test to capgen_test; codee format test/capgen_test/*.F90 #722](https://github.com/NCAR/ccpp-framework/pull/722)
 - [Dashes in suite names are causing failures Issue#723](https://github.com/NCAR/ccpp-framework/issues/723)
 - [Add more break points for long lines#727](https://github.com/NCAR/ccpp-framework/pull/727)
   - Superseded [When allocating dyn_const_array pre-calculate size to avoid line length limits#724](https://github.com/NCAR/ccpp-framework/pull/724)
   - Needs review from NOAA, reply from Steve
 - [Update codee formatter to require a space after .not. Issue#728](https://github.com/NCAR/ccpp-framework/issues/728)

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
   - Some movement!
 - [DRAFT FOR DOM: Feature/capgen_for_fuji #718](https://github.com/NCAR/ccpp-framework/pull/718)

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
 - [Add threading and multi-instance test for capgen](https://github.com/NCAR/ccpp-framework/issues/721)

## New items for discussion

<!--
- Issue backlog/triage
None this week, will revisit next time
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-02-19)


## Other business

## Meeting notes

- Overall concerns about getting capgen into the UFS
  - Things are moving too slowly, Navy wants capgen by end of June but how feasible is that?
    - Dom could help potentially
  - Do we simplify the code somehow so that it’s easier to maintain? Pulling some things from capgen, some from prebuild
    - General consensus is yes, but we don’t have time to do it
  - We could see if we could get Steve to write developer/design documentation for capgen to ease spinup going forward
    - Cheryl: we could get Claude to write some initial documentation to start from (perhaps we’ll see if Haipeng can do this)
  - Plan:
    - Courtney and Dustin will work on plugging away at the DDT issue, hope to have update by end of the month
      - Perhaps could try hackathons to move forward (others could also attend to learn more)
    - Dom will ask his sponsors if he can get 20% time on capgen
    - We’ll ask Haipeng to generate some initial documentation from Claude 
    - We will ask Steve about finalizing the documentation so we can “formally” hand off the code to us (from him)

- Add threading test to capgen_test + codee formatting (#722)
  - Courtney to review
  - Still need multi instance capability (from Steve, hopefully)
- Dashes in suite names are causing failures (#723)
  - Michael prefers disallowing dashes in the suite names
  - Should update the xml schema to check for that (also group names)
  - Dom to implement, Michael to update the documentation

