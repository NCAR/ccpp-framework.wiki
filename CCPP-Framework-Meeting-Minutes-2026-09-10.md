## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Courtney Peverley, Jesse Nusbaumer, Dom Heinzeller, Cheryl Craig, Soren Rasmussen, Dustin Swales, Jordan Powers

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉
   - Successfully brought in capgen_v1 into the UFS!

 - DOCUMENTATION: [Updates for capgen-v1](https://github.com/NCAR/ccpp-doc/pull/81)
   - Working through final comments


### Issues

 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)

### Drafts/On Hold


## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-08-27)

## Other business

## Meeting notes
- No bugs popped up in UFS post-capgen-v1 merge
- Documentation PR
  - Mike reviewed yesterday; Dustin addressing comments
  - Remaining comment about advected argument to the constituents getter in the cap (Courtney to look into and respond with clearer wording)
  - Dom will address multi-instance documentation in future PR
  - When we merge, we have to go back and update the links to point to the development branch
  - Dustin hoping to finish this today
- Outstanding things (capgen v. prebuild):
  - Prebuild used to have a variable tracking script - we need a way to remake this in capgen
    - Mike to open an issue
  - Debugging capability documentation (debug schemes were hard to keep up to date and are now gone)
    - Dom to open an issue
- Update wiki
  - Mike hoping to get to that in the next week or so
- Claude with DOD systems?
  - How does this impact us/Dom?
    - Dom can use it on his UCAR laptop (for stuff like the framework that’s not protected)
- We’ll meet in two weeks
