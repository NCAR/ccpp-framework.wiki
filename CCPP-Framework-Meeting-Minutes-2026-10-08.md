## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Dom Heinzeller, Jesse Nusbaumer, RhaeSung Kim, Jordan Powers, Cheryl Craig, Courtney Peverley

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
