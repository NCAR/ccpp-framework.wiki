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

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762)
   - Do we need an issue to track the work or does this PR suffice?

 - [Suite variable tracker for Capgen.- #785](https://github.com/NCAR/ccpp-framework/pull/785)

### Issues

 - [Inaccurate err msg when there is a trailing character of & at the end of the line #788](https://github.com/NCAR/ccpp-framework/issues/788)
   - Dom proposed one of two fixes, the second of which is preferred
     - Fix A: [Bugfix/duct-tape solution to detect line continuation the compiler may not see #789](https://github.com/NCAR/ccpp-framework/pull/789)
     - Fix B (no PR yet): Set a configurable line-length limit that capgen adheres to.

### Drafts/On Hold

## New items for discussion

 - Cadence for framework updates to CCPP-SCM? Also, updates to UFS now that Grant is leaving?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-10-08)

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
  - Dom working on “better” bugfix
  - Closed #789
- Dom to create test for subcycle issue that Haipeng brought up and fixed in capgen-v0 (we didn’t merge that)
- Cadence for cadence updates to SCM? Also Grant leaving - what does that mean?
  - Dustin - transition to capgen changes things (Dom did capgen-v1 PR to SCM); probably won’t change much until we change the hash when we merge to main
  - Probably will be infrequent to update framework hash in SCM (until we maybe do some physics development?)
  - CAM-SIMA folks will be introducing constituents mods in the near-ish future
    - Will likely want to update SCM hash occasionally to make sure things don’t break
  - Tracy & Soren will keep doing SCM mods
  - Grant leaving - handoff is to Dustin for UFS side
  - GSL folks hiring someone for code management for fire weather team & integrate constituents into UFS model!
- Dom - How much are NCAR folks involved in xDSL, C++, etc discussions for capgen?
  - Jesse - motivator is to get GPU capabilities (probably through C++/Kokkos or Python JAX)
    - 3 options - 2 involve adding stuff to capgen-v1
      - xDSL
      - Brian Dobbins’s mods
      - Move code fully over to another language? Would need to convert framework as well.
    - Python buys you auto-differentiability; C++ buys you performance (hopefully)
    - Dom working with Brian D on refining his mods
  - NOAA folks going down vendor-specific NVIDIA route
    - Actual performance improvements are TBD..

- Meeting cadence
  - We’ll plan on biweekly (but will leave weekly on the calendar and cancel if nothing)


