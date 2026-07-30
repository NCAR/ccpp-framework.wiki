## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Soren Rasmussen, Courtney Peverley, Dustin Swales, Jesse Nusbaumer, Jordan Powers, RhaeSung Kim

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉
 - [Fix local name collisions between group cap dummy arguments and locals #771](https://github.com/NCAR/ccpp-framework/pull/771)
    - https://github.com/NCAR/ccpp-framework/issues/772
    - Needs reviews

 - DOCUMENTATION: [Updates for capgen-v1](https://github.com/NCAR/ccpp-doc/pull/81)

### Issues

 - [ccpp-capgen v1: a unified successor to ccpp-prebuild and ccpp-capgen v0 #759](https://github.com/NCAR/ccpp-framework/issues/759)
 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)
 - [Post capgen v1 unification: recreate CCPP variable tracker and add debugging feature #770](https://github.com/NCAR/ccpp-framework/issues/770)

### Drafts/On Hold
 - [[WIP feature/capgen-v1] Add missing check for (metadata-)protected variables, reorganize how Claude keeps track of future work #773](https://github.com/NCAR/ccpp-framework/pull/773)

## New items for discussion
 - Dom's presentation from CCPP developers meeting: https://docs.google.com/presentation/d/1eY-cYRzqhr1plxv3fCIUebu4Cuwxy17W/edit?slide=id.p1#slide=id.p1

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-07-16)

## Other business

## Meeting notes

Capgen-v1 updates
- Per Dustin, ready to go for PR for UFS
  - They’ll start looking at it today
- Documentation
  - Dom reviewed
  - Courtney added some stuff about constituents
  - Should we modify the ccpp-doc stuff to be more generic?
    - We all basically agree that that would be nice, but not likely to happen right now.
    - Maybe it’s just a bridge we cross if we ever get other participant models that don’t already have things documented
  - Dom’s going to run through Claude and get a “common errors, common solutions” section
  - Need to remove / update debugging section
  - Dom has been asked to add info about multi-instance
- Mike out for the next 3 weeks
  - We have his blessing to merge the documentation stuff
- Name collision issue & PR
  - Courtney & Haipeng to make sure it’s not an issue in v1
  - If not, can merge this without super in-depth review

- UCAR enterprise github stuff
  - If we want people from NOAA, Navy, etc to be added to NCAR/ccpp-framework, we may need to move it out of “NCAR”
  - Non-NCAR staff can currently be admins, but there might be a change in that in the fall
  - If we need to move this… where?
    - “CCPP_project”?

- We'll meet next week w/o Mike