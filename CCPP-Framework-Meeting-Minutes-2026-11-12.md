## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [Notes](#meeting-notes)

***
Attendees: Soren Rasmussen, Dom Heinzeller, Courtney Peverley, Dustin Swales, RhaeSung Kim, Cheryl Craig, Jordan Powers, Jesse Nusbaumer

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

## New items for discussion

 - 

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-10-22)

## Other business

## Meeting notes
- AI policy?
  - Need a policy, then will need an associated AGENTS.md
  - Require issues / PRs / tags / everything to be submitted by a human?
    - General consensus here.
    - Example language from spack-stack: “The spack-stack project, including its submodules spack and spack-packages, requires all GitHub contributions—including issues, pull requests, discussions, and comments—to be submitted by a real person. Contributions that are developed with the assistance of large language models (LLMs) or AI agents are welcome, provided that a human author has reviewed and remains responsible for the language, code, and other proposed changes. Fully autonomous AI-generated contributions will be rejected. The spack-stack maintainers may also reject, at their sole discretion, contributions that contain excessive prose or otherwise indicate insufficient human review.”
  - Soren will create an issue
- Dustin’s next task will be removing shim layer, progress?
- We'll meet in 2 weeks.
