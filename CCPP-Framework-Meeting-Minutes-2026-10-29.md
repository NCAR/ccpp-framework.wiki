## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [Notes](#meeting-notes)

***
Attendees: Soren Rasmussen,

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762)
   - Do we need an issue to track the work or does this PR suffice?

 - [\[feature/capgen-v1\] Enforce 132-character line-length limit for scheme Fortran, warn for host Fortran - #794](https://github.com/NCAR/ccpp-framework/pull/794) Fixes [Issue #788](https://github.com/NCAR/ccpp-framework/issues/788)

### Issues

 - [Inaccurate err msg when there is a trailing character of & at the end of the line #788](https://github.com/NCAR/ccpp-framework/issues/788)
   - Dom proposed one of two fixes, the second of which was implemented
     - Fix A: [Bugfix/duct-tape solution to detect line continuation the compiler may not see #789](https://github.com/NCAR/ccpp-framework/pull/789)
     - Fix B ([PR#794](https://github.com/NCAR/ccpp-framework/pull/794)): Set a configurable line-length limit that capgen adheres to.

### Drafts/On Hold

## New items for discussion

 - Release Tags. 
   - Want to confirm there aren't any framework versioned releases planned, i.e. `v8.0.0`. 
   - Just tags for the host model, e.g. `{host_model}_{date, version number}`

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-10-15)

## Other business

## Meeting notes
- No new issues
- Replace ccpp-prebuild and ccpp-capgen v0 with capgen v1 (#762)
  - Related [issue](https://github.com/NCAR/ccpp-framework/issues/759)
  - SIMA folks actively transitioning to v1
- Suite variable tracker (#785)
  - Dustin still working on this - needs to update the documentation
    - When documentation updated, will take this PR out of draft
- Inaccurate err msg when there is a trailing character (#788)


- Meeting cadence
  - Biweekly, will remove next weeks `11.05.2026` from the calendar, unless there is an objection


