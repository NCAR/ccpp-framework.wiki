## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Dustin Swales, Jordan Powers, RhaeSung Kim, Soren Rasmussen, Cheryl Craig, Dom Heinzeller, Courtney Peverley

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [[capgen-v1] Remove redundant suite name from suite cap symbols #787](https://github.com/NCAR/ccpp-framework/pull/787)
   - Still needs reviews
   - Solves [Issue 786](https://github.com/NCAR/ccpp-framework/issues/786)

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762)
   - Do we need an issue to track the work or does this PR suffice?

 - [[feature/capgen-v1] Bug fix in group_cap.py: use full access path for variables that are not control #790](https://github.com/NCAR/ccpp-framework/pull/790)
   - Resolves [#791](https://github.com/NCAR/ccpp-framework/issues/791)
   - Needs reviews

 - [v0: fix loop variable of a nested variable-count subcycle #792](https://github.com/NCAR/ccpp-framework/pull/792)
   - Needs reviews

### Issues

 - [Inaccurate err msg when there is a trailing character of & at the end of the line #788](https://github.com/NCAR/ccpp-framework/issues/788)
   - Dom proposed one of two fixes, the second of which is preferred
     - Fix A: [Bugfix/duct-tape solution to detect line continuation the compiler may not see #789](https://github.com/NCAR/ccpp-framework/pull/789)
     - Fix B (no PR yet): Set a configurable line-length limit that capgen adheres to.

 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)
   - Dom made some updates to the [Governance page](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Governance) last week ([diff](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Governance/_compare/9490f2e0cb02e21b9e096d659ff52b5194477571...9ab27f36d52e86268d121fc4e0ed76993df730a2))
   - Will resolve if there are no further comments

### Drafts/On Hold
 - [Suite variable tracker for Capgen.- #785](https://github.com/NCAR/ccpp-framework/pull/785)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-10-01)

## Other business

## Meeting notes
- v0 fix loop variable of a nested variable-count subcycle (#792)
  - Needs reviews from everyone (Courtney, Dustin, Dom)
  - Not a problem in v1, but the test isn’t there in v1
    - Dom will add the test to v1
  - Courtney & Jesse think we probably don’t need this - Courtney closed it.
- Inaccurate err msg when there is a trailing character of & at the end of the line (#788)
  - Dom wants better fix - hasn’t had time to work on it (will work on it tomorrow and will close #789 when it’s open
  - Targeting less complexity
- Update wiki
  - Everyone ok with it; Michael will close the issue
- Suite variable tracker (#785)
  - Dustin updated the PR yesterday
  - Can see usage examples in Dustin’s [PR to update the ccpp-docs](https://github.com/NCAR/ccpp-doc/pull/85)
  - Dom - maybe we reuse some routines, etc from within capgen, rather than all of it being standalone?
    - If we don’t reuse subroutines from capgen library, we should have tests
  - Dustin will take it out of draft/ping everyone when it’s ready for review
- Codee + code modernization
  - Moving F77 to F90 files. Dustin recommends starting with dcycle_2t3.F (small, probably won't get pushback)
  - don't need to use Codee specifically, but need _some_ tool
  - plan is to start with what we have for the framework and agree on some defaults/standards (compare vs. SIMA's fortitude settings)
    - postpone discussions until november, after CESM3 deadline (conversion to F90 can happen in the meantime? maybe? although without an agreed-upon standard, we'll have to do it twice...)