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
- Dom has fun Frank-N-Furter costume
- Enforce 132-character line-length limit for scheme Fortran (#794)
  - Courtney had a question about control tables - Dom to look into but thinks things are ok.
- Replacing prebuild & capgen-v0
  - Still waiting on CAM-SIMA transition
    - CAM-SIMA transition will include full compatibility layer (will be pared down later)
  - Dom [reviewing AI generated code](https://docs.google.com/spreadsheets/d/1FVrui_csqkWc7Vb_STKjTdzQzWE6gwlr/edit?pli=1&gid=1961779309#gid=1961779309); trimming comments.
  - Would like to finish this review before CAM-SIMA transition
    - CAM-SIMA waiting on a couple of physics PRs, then needs at least a couple weeks of review
- Dustin’s variable tracker (#785)
  - No updates on Dustin’s end; has been busy
- Tagging
  - SCM release upcoming - v8.0.0
    - Tag already existed
  - Need to make sure we don’t tag models that aren’t ours & avoid using AI agents to make tags
  - Dustin will take a stab at rewording the documentation to include the flexibility we want (EITHER date or release)
- AI policy?
  - Need a policy, then will need an associated AGENTS.md
  - Require issues / PRs / tags / everything to be submitted by a human?
    - General consensus here.
    - Example language from spack-stack: “The spack-stack project, including its submodules spack and spack-packages, requires all GitHub contributions—including issues, pull requests, discussions, and comments—to be submitted by a real person. Contributions that are developed with the assistance of large language models (LLMs) or AI agents are welcome, provided that a human author has reviewed and remains responsible for the language, code, and other proposed changes. Fully autonomous AI-generated contributions will be rejected. The spack-stack maintainers may also reject, at their sole discretion, contributions that contain excessive prose or otherwise indicate insufficient human review.”
  - Soren will create an issue
- Dustin’s next task will be removing shim layer
- We'll meet in 2 weeks.

