## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees:

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉
   - Successfully brought in capgen_v1 into the UFS!
     - Next step will be to remove the shim layers and legacy features/flags from the UFS code.
     - Also a few UFS regression tests were slightly slower, but that might just be some differences in flag/parameter options.
     - Dom:  How do we bring in the UFS-associated changes back into the main CCPP-framework branch?
       - Dustin:  That is happening right now.  Soren is working on it.
     - Jordan:  What are the next steps?
       - Courtney: This PR will be merged in FY27, which is when CAM-SIMA will bring the branch in.  

 - [Fix three correctness findings from PR #762 review #777](https://github.com/NCAR/ccpp-framework/pull/777)
   - Needs reviews from stakeholders (and Haipeng). 

 - DOCUMENTATION: [Updates for capgen-v1](https://github.com/NCAR/ccpp-doc/pull/81)
   - No one has done anything this week. 

### Issues

 - [ccpp-capgen v1: a unified successor to ccpp-prebuild and ccpp-capgen v0 #759](https://github.com/NCAR/ccpp-framework/issues/759)
 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)


### Drafts/On Hold


## New items for discussion

  - Dom:  Is there any other capgen v0 fixes that might come up that will impact v1?
    - Courtney:  There _might_ be some constituents changes, but not sure when that will come up. 

  - Will cancel next week's CCPP-framework meeting (to give Mike a breather).

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-07-30)

## Other business

## Meeting notes