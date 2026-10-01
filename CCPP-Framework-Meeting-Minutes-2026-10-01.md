## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, 

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [[capgen-v1] Remove redundant suite name from suite cap symbols #787](https://github.com/NCAR/ccpp-framework/pull/787)
   - Still needs reviews
   - Solves [Issue 786](https://github.com/NCAR/ccpp-framework/issues/786)

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉
   - CAM/SIMA work to begin soon?

 - [[feature/capgen-v1] Bug fix in group_cap.py: use full access path for variables that are not control #790](https://github.com/NCAR/ccpp-framework/pull/790)
   - Resolves [#791](https://github.com/NCAR/ccpp-framework/issues/791)

 - [v0: fix loop variable of a nested variable-count subcycle #792](https://github.com/NCAR/ccpp-framework/pull/792)

### Issues

 - [Inaccurate err msg when there is a trailing character of & at the end of the line #788](https://github.com/NCAR/ccpp-framework/issues/788)
   - Dom proposed one of two fixes, the second of which is preferred
     - Fix A: [Bugfix/duct-tape solution to detect line continuation the compiler may not see #789](https://github.com/NCAR/ccpp-framework/pull/789)
     - Fix B (no PR yet): Set a configurable line-length limit that capgen adheres to.

 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)
   - Mike updated all (?) pages in need of update, welcome review and comments:
     -  [main Wiki page](https://github.com/NCAR/ccpp-framework/wiki) ([diff](https://github.com/NCAR/ccpp-framework/wiki/Home/_compare/83298a46f32355c18fdb125ec8ee2ea3cf4df094...b81780a97d258a6704607bf36d1dfbf235eb9cf2))
     - [How to ask a question, report a bug, or ask for a new feature](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature) ([diff](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature/_compare/68477173edabaadfa947d991ed86259fdea17e08...754d5a1ee12c05df5302608c5d6e2b164ec949c9))
     - [Development workflow](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow) ([diff](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow/_compare/83da5e5f2d01c42d43290d549c84a5bc02f05ff5...488b7b7754e1c5cb2ab53273324f402e8adacb2a))
     - [Governance page](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Governance) ([diff](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Governance/_compare/88a470b32c967ac1c6bd3638a59eabc34397e08b...9490f2e0cb02e21b9e096d659ff52b5194477571))
       - Noted here that this is a draft, since I assume we will iterate

### Drafts/On Hold
 - [Suite variable tracker for Capgen.- #785](https://github.com/NCAR/ccpp-framework/pull/785)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-09-24)

## Other business

## Meeting notes
