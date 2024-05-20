## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Mike Kavulich, 

## Meeting time
  Clear winner: Thursday 9:30-10:30 AM, Mountain Time

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [Constituent updates PR#549](https://github.com/NCAR/ccpp-framework/pull/549)
   - Ready for testing?
 - [Add support (and tests) for optional arguments in ccpp_prebuild PR#552](https://github.com/NCAR/ccpp-framework/pull/552)
   - Ready for testing?
 - [Add script to check fortran vs metadata without a host model PR#558](https://github.com/NCAR/ccpp-framework/pull/558)
   - Ready for merge?
 - [Handle dimensions for promoted variables PR#562](https://github.com/NCAR/ccpp-framework/pull/562)
   - Ready for testing?

**It looks as if all of the above are ready or close to ready, does it make sense to combine testing for ufs-weather-model?**
 - [Create citation file for Zenodo DOI Issue#564](https://github.com/NCAR/ccpp-framework/issues/564)
 - [ubuntu-latest workflow updates Discussion#565](https://github.com/NCAR/ccpp-framework/discussions/565)
 - [Complete implementation of optional arguments / active variables in capgen Issue#566](https://github.com/NCAR/ccpp-framework/issues/566)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Add water variables PR#69](https://github.com/ESCOMP/CCPPStandardNames/pull/69)
   - Some questions about hail and graupel, and "total" water

## New items for discussion
- CCPP Framework development cycle
  - [Discussion on Issue 553](https://github.com/NCAR/ccpp-framework/issues/553)
    - Proposal 1: development branch in addition to main
      - Preferred option from CGD group
      - Tagging needed? On main or on develop?
      - Who will initiate PRs from develop to main, and when?
    - Proposal 2: Forking for individual apps
      - Less desired option from CGD group


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-04-29)

## Other business

## Meeting notes

**CCPP Framework**
- Highest priority PR = #552
  - Dustin to review; possibly Michael K
  - Scheduled in queue for this week
- Dustin to review constituents PR
- Metadata checker script
  - Has been used, but not approved yet
  - Dom to review; Steve to re-review
- Promoted variable dimensions handling
  - Courtney to add some more testing/error handling while we review other PRs

**Standard Names**
- Add water variables #69
  - Michael K to finish review soon
  - CGD SE to review if time
  - Dom updated branch protection rules so in the future code owners will be added as reviewers

**Discussion**

