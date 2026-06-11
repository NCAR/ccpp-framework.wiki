## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Dom Heinzeller, Cheryl Craig, Courtney Peverley, Jordan Powers, RhaeSung Kim

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - None new

### Issues

 - [Update on capgen-ng Issue#759](https://github.com/NCAR/ccpp-framework/issues/759)
   - [Rethinking horizontal dimensions Issue#760](https://github.com/NCAR/ccpp-framework/issues/760)

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689) - worth adding as additional test in capgen-ng?
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690) will be closed by #759
 - [DRAFT Update to capgen-ng "sneak preview"](https://github.com/NCAR/ccpp-framework/pull/761)

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)

## New items for discussion

 - Is there any updated version of the [CCPP requirements document](https://dtcenter.org/sites/default/files/community-code/ccpp-requirements-historical.pdf)? Or just the information in the [technical documentation](https://ccpp-techdoc.readthedocs.io/en/latest/index.html)?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-06-04)

## Other business

## Meeting notes
capgen-ng updates from Dom
- DTC discussion landed on “capgen v2” as preferred name
- As of today, Dom can reproduce all 200 capgen / CAM-SIMA tests b4b
  - Includes constituent ordering hack in one of the CAM-SIMA tests to verify that the ordering is indeed causing the answer differences
  - Will ultimately want to change things to get qv first (because it’s the largest number)
    - Mike: should this be configurable? Maybe? Perhaps down the line.
  - Also included compatibility layer in CAM-SIMA to get it to work with new capgen-ng interfaces
- No bug fixes from CAM-SIMA testing needed to be re-fixed for NEPTUNE/UFS
- Dustin can build UFS caps; can build several suites
  - Has problems with 32bit and fast physics; Dom will look into it today if he has time
- Capgen calls init routines of all the schemes as many times as the schemes appear in the suite; capgen-ng runs init routines exactly one time (init schemes should be idempotent)
- Dom: are the CAM-SIMA tests representative of everything?
  - Courtney: yes, with the caveat that we have not tested the WRF physics. We’ll have to do that before transitioning to capgen-ng
  - Cheryl: we’d like to get Haipeng to bring capgen-ng stuff into his dev branch(es) to see if he has problems
    - Known changes: scheme_name length; finalize -> final; module_name metadata field
- Branch maintenance & transitioning to v2 / ng
  - ccpp-physics has multiple branches we have to maintain
  - Maybe we need to get to a point when all models are ready; then can coordinate when we’re ready to switch
- Code review
  - Dom: probably no one will be able to do a line-by-line review
  - We do have to do a higher-level review; does it seem extensible to include what we know we’ll need in the future? (ex. gpus)
  - Can start looking at code now (PR #671 in the framework)
- When PRs come in…
  - Who do we need to tell about the transition, and what documentation can we point them to?
  - Probably need a different system than markdown files that require download and aren't easy to read
- We will need to document!
  - Can set Claude on it, but will need to de-verbosify it
- Performance
  - Run-time performance about on par with capgen
  - Code generation performance is faster
    - prebuild: 12s
    - capgen-ng: 10-11s
    - capgen: 230s
    - Dom expects minimal to no difference on memory side for CAM-SIMA, but no data for that currently (based on the way things were allocated before vs now)

Cheryl: Do we have a requirements document since the one from 2018?
- Dom - Ligia and Steve might know?
  - Mike to ask at DTC meeting to see if Ligia knows
- How much is overlapping with the technical docs? Unclear.
- Jordan has some CCPP reference documentation stuff from CCPP review at NCAR - will send to Cheryl
  - May get some of [this stuff](https://docs.google.com/document/d/1ShlsLQ0cb5u_YMoZpsmeyIJuLzYEd5_G/edit?pli=1) on the wiki for future reference

We’ll meet in 2 weeks (Mike won’t be there)
