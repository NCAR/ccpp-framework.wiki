## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dustin Swales, Cheryl Craig, Jesse Nusbaumer, Courtney Peverley, Jordan Powers, RhaeSung Kim, Michael Waxmonsky, Soren Rasmussen, Dom Heinzeller

## GitHub  [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)


 - [Allow output allocatable variables without specific dimensions #667](https://github.com/NCAR/ccpp-framework/issues/667)
   - Did we discuss this last week?

 - Updates to main
   - [Update main from develop 2025/07/24 #668](https://github.com/NCAR/ccpp-framework/pull/668)
     - Testing failed in ccpp_prebuild
   - [Bug fixes for ccpp_prebuild to work with partially case-insensitive capgen parser #669](https://github.com/NCAR/ccpp-framework/pull/669)
     - Still problems in SCM?

### Drafts/On Hold
 - [[DRAFT] Feature/standard name checker #672](https://github.com/NCAR/ccpp-framework/pull/672)

## New items for discussion

- Issue backlog/triage
  - [Framework must enable automatic array transformations #348](https://github.com/NCAR/ccpp-framework/issues/348)
  - [Add "species_name" metadata property? #351](https://github.com/NCAR/ccpp-framework/issues/351)
  - [Require ccpp_physics_initialize to list all suites? #352](https://github.com/NCAR/ccpp-framework/issues/352)
  - To be continued...


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-07-24)


## Other business


## Meeting notes
- Allow output allocatable variables without specific dimensions (#667)
  - Init phase only
  - Dom & Dustin: can grab dimensions in register phase & allocate in the init phase
  - Maybe we remove the “allocatable” attribute?
    - Michael K pinged Steve
- Updates to main
  - Dustin ran into a answer difference with the RRTMGP test
    - Host-side changes in UFS causing the issues
  - Dom - try using GFS debug scheme
  - Courtney - maybe try diffing the caps between the new host & old host
  - Dom - try in debug mode?
    - Dustin - no RRTMGP debug test by default, can try
  - Once #669 is merged, can merge the develop -> main PR
  - cmake environment variables discussion
    - Dom votes for not changing it (especially in this PR)
    - Michael W - concern about name conflicts
      - Will open an issue if he desires
- DRAFT: feature/standard name checker (#672)
  - Maybe it should go in the standard names repo?
    - Tool already exists!
    - Only on main branch
  - SIMA currently using it to check standard names manually
  - Maybe host models have their own host dictionary in the future?
  - Can do incremental clean-up - scheme by scheme
  - Unification of standard names is a longer term goal, unfortunately
  - Michael to close PR

**Backlog issues**
- Framework must enable automatic array transformations (#348)
  - Dustin - we’ve implemented at least part of this with the transforms code
  - Handled by interstitials so this feels like something that’s desired but not exactly critical?
  - Dom - a big plus for GPU support
    - Can use existing transform framework
    - Can at least test this to see if it already works
  - Add “species_name” metadata property? (#351)
    - Dom - as long as the standard name rules are good, standardized, and enforced, we should be ok
    - Opting to not implement

