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
   - Linked to Issue [#759](https://github.com/NCAR/ccpp-framework/issues/759)

 - [\[feature/capgen-v1\] Enforce 132-character line-length limit for scheme Fortran, warn for host Fortran - #794](https://github.com/NCAR/ccpp-framework/pull/794) Fixes [Issue #788](https://github.com/NCAR/ccpp-framework/issues/788)

 - [Bug fix for constituents e2e tests / add memory-sanitizer test in GH actions - #795](https://github.com/NCAR/ccpp-framework/pull/795) Fixes [Issue #796](https://github.com/NCAR/ccpp-framework/issues/796)


### New Issues

 - [[capgen-v1] GitHub actions workflows always use gfortran-11 #796](https://github.com/NCAR/ccpp-framework/issues/796) - Fixed in [PR #795](https://github.com/NCAR/ccpp-framework/pull/795)
 - [Constituent registration aliases memory in both directions (host <-> framework; use-after-free bugs) #797](https://github.com/NCAR/ccpp-framework/issues/797)
  - [Add an AI Policy #799](https://github.com/NCAR/ccpp-framework/issues/799)



### Drafts/On Hold
 - [Enforce 120-character line-length in auto-generated caps and end-to-end tests; add LLVMFlang compiler flags](https://github.com/NCAR/ccpp-framework/pull/798)
 - [Suite variable tracker for Capgen. - #785](https://github.com/NCAR/ccpp-framework/pull/785)

## New items for discussion

- [Courtney] AI policy - can we require issue & PR text to be _written_ by a real person?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-10-22)

## Other business

## Meeting notes
- #762 - migration to capgen-v1
  - SIMA folks working on migration; hoping by end of the year
- #795 - constituents end to end test bugfix
  - Needs review from NOAA folks
  - First step of the fix - needed before fix for #797 can be added
- #799 - add AI policy
  - Courtney to add her comment about preference for no AI-generated text in issues/PR to the issue
- We’ll meet in 3 weeks


