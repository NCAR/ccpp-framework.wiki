## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Cheryl Craig, RhaeSung Kim, Jordan Powers, Courtney Peverley, Michael Waxmonsky, Jesse Nusbaumer

## GitHub  [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Needs conflict resolution, re-review from Courtney

 - [Numerical dimension indices error in capgen Issue#661](https://github.com/NCAR/ccpp-framework/issues/661)
   - [Throw clearer error message when integer dimension indices are present; two bugfixes #662](https://github.com/NCAR/ccpp-framework/pull/662)

### Drafts/On Hold

## New items for discussion
- (Courtney) Add logic to the framework to enforce the suite name matching the SDF xml filename?


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-06-12)


## Other business


## Meeting notes
- Michael testing refactor (#612)
  - Michael working on merging, having issues with var_compatibility test & pfUnit
    - Michael and Courtney to wrestle with more before potentially giving up on pfUnit
- Throw clearer error message when integer dimension indices are present (#662)
  - Needs reviews

- Enforce rule that suite name = xml file name?
  - This IS a rule, so Courtney will open an issue to enforce it and let others chime in if they dissent


