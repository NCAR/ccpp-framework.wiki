## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Courtney Peverley, Jesse Nusbaumer, Cheryl Craig, RhaeSung Kim, Jordan Powers

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Add more break points for long lines#727](https://github.com/NCAR/ccpp-framework/pull/727)
   - Still waiting on Steve's reply

 - [Bug fix for XML schema 2.0: require valid Fortran IDs for schemes, groups, and suites #730](https://github.com/NCAR/ccpp-framework/pull/730)
   - Will resolve [#723](https://github.com/NCAR/ccpp-framework/issues/723)

 - [Remove verticalLoop suite object #731](https://github.com/NCAR/ccpp-framework/pull/731)

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
 - [DRAFT FOR DOM: Feature/capgen_for_fuji #718](https://github.com/NCAR/ccpp-framework/pull/718)

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
* No new issues/PRs

## New items for discussion

<!--
- Issue backlog/triage
None this week, will revisit next time
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-03-26)


## Other business

## Meeting notes
- More break points for long lines (#727)
  - Waiting to hear from Steve on Codee stuff
    - Steve is out right now - need to understand what he’s trying to do
    - Dom will pull Steve’s branch and try to get it to pass in the interim (it’s holding up Haipeng)
- Bug fix for XML schema 2.0 (#730)
  - Enforces valid fortran identifiers for scheme names (no dashes)
  - Schema 2.0 is the schema that enables nested suites (not back-porting the fix because it already will fail, just a bit later)
  - Needs review from all SIMA (Courtney to do)
- Remove verticalLoop suite object (#731)
  - Waiting for Dustin to respond to review requests

- Github will start incorporating copilot soon
  - Might be related to the weird code coverage report that popped up yesterday on a merged PR from 2020

- We’ll meet 04/16, Dom won’t be there but we can loop him in during the hackathon the next day
