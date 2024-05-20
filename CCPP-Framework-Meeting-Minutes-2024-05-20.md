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

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-04-29)

## Other business

## Meeting notes
**CCPP Framework**
- Testing on #552 - hasn’t been bumped up to top of the queue
- Test #549, #558 and #562 together?
  - Seems OK to people
  - Courtney to merge other two into constituents PR and link to the other PRs
  - To get into queue: we tell them we’re ready and then they’re in charge
  - Dustin will tell them we’re ready
- Issue #565 - updates in Dom’s PR

**Standard Names**
- PR #69
  - Need rules to explain what “total water” means

**Discussion**
- Michael K to update wiki with new development cycle info - will try to get that in before we cut the development branch

