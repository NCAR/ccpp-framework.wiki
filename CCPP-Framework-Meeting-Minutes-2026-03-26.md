## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Courtney Peverley, Jesse Nusbaumer, Dustin Swales, Cheryl Craig, Jordan Powers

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
* No new issues/PRs

## New items for discussion

<!--
- Issue backlog/triage
None this week, will revisit next time
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-02-19)


## Other business

## Meeting notes
- Add break points for long lines (#727)
  - Superceded Haipeng’s fix
  - Codee formatter issues, Steve iterating with Dom
  - Needs review from NOAA - Dustin to take
- Update codee formatter to require space after .not. (#728)
  - Dom to do, but probably after Steve’s PR is merged (so as not to create a gross merge situation)

- GNU failure / DDT passing (#689)
  - Started with Courtney’s work getting the arguments right on host and suite cap
  - Dustin working on getting other pieces working
    - Running into issues with vertical looping (new in capgen)
      - Dom suggests we remove this feature; will discuss with Steve (but Dom & Courtney agree that we don’t need it)
      - Dustin to open an issue proposing to deprecate
- Dashes in suite names causing failures (#723)
  - Dom will be making the code changes; Michael will update the documentation
- DRAFT FOR DOM (#718)
  - Dom will get time to work on NEPTUNE + capgen starting next week
  - Will start with integrating capgen / getting build set up (using data table)

- CCPP / chemistry developers want info on history of CCPP/capgen
  - Ligia requested Dom, Dustin, Courtney to present on it May 6 (CCPP physics meeting)

- We’ll meet next week (ISS conference is the week after)



