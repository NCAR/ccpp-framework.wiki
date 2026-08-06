## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Courtney Peverley, Jesse Nusbaumer, Dom Heinzeller, Cheryl Craig, RhaeSung Kim, Jordan Powers, Dustin Swales

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉
    - UFS integration update?
    - Dustin:  Everyone seems happy with it, but still hasn't been merged yet (people could just be on vacation).  There are also failing CI tests, but is likely not fully related to the framework updates.
    - Dustin:  In good news, the CATChem team is already building tests for the new constituents infrastructure (https://github.com/bbakernoaa/CATChem/tree/feature/tuv-x/drivers/ccpp).  
 - [Fix local name collisions between group cap dummy arguments and locals #771](https://github.com/NCAR/ccpp-framework/pull/771)
    - https://github.com/NCAR/ccpp-framework/issues/772
    - Needs reviews
 - [Add missing check for (metadata-)protected variables, reorganize how Claude keeps track of future work](https://github.com/NCAR/ccpp-framework/pull/773)
   - Most of the PR is not for the bug-fix, but for setting up a system to help Claude record what all future work is needed (including the relevant context).
   - Eventually this file will be removed, it is just needed during the transition to the new framework.

 - DOCUMENTATION: [Updates for capgen-v1](https://github.com/NCAR/ccpp-doc/pull/81)
   - Dustin:  We need to provide a section on testing, and we need a section on common error messages and debugging techniques.
   - Dom:  I can cover the multi-instance section, but will likely just try to point to the current tests as examples of how to do multi-instance implementation.
     - Dustin:  Will open an issue where we link to the end-to-end tests instead of just repeating the examples in the docs.
   - Courtney:  https://escomp.github.io/CAM-SIMA-docs/conversion/check-metadata/

### Issues

 - [ccpp-capgen v1: a unified successor to ccpp-prebuild and ccpp-capgen v0 #759](https://github.com/NCAR/ccpp-framework/issues/759)
 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)
 - [v1: two host variables sharing a local name with different standard names will compile but clobber silently](https://github.com/NCAR/ccpp-framework/issues/774)
 - [Implement "is_initialized" method in constituents object](https://github.com/NCAR/ccpp-framework/issues/775)
 - Dom:  May be good to make sure that capgen-v1 has the workflow necessary for this capability.
 - Courtney:  Not aware of any issues related to the framework workflow, but would be good to double check.

### Drafts/On Hold
 - [[WIP feature/capgen-v1] Add missing check for (metadata-)protected variables, reorganize how Claude keeps track of future work #773](https://github.com/NCAR/ccpp-framework/pull/773)

## New items for discussion
 - NCAR Github discussion:
 - For now non-UCAR users are allowed to be repo admins, but that might change by the end of the year.
 - Just in case Dom grabbed the following Github org name:  https://github.com/earth-system-modeling/

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-07-30)

## Other business

## Meeting notes