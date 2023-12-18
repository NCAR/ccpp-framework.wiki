## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Mike Kavulich,

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [PR 504: Feature capgen transforms](https://github.com/NCAR/ccpp-framework/pull/504)
   - Waiting on reviews from Steve and Michael W.
 - [PR 512: Add debug switch to capgen (perform variable allocation checks etc)](https://github.com/NCAR/ccpp-framework/pull/512)
   - Ready to merge?
 - [PR 517: CCPP-physics Issue #127 Fix](https://github.com/NCAR/ccpp-framework/pull/517)
   - Ready to merge?
 - [Discussion 518: Setting error codes other than 1?](https://github.com/NCAR/ccpp-framework/discussions/518)


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Issue 50: Add suffix to indicate a 3D field has an additional point above the model top](https://github.com/ESCOMP/CCPPStandardNames/issues/50)
   - Related: [PR 51 (draft): Add including_point_above_model_top suffix](https://github.com/ESCOMP/CCPPStandardNames/pull/51)
     - Steve will update this PR with new suggested fix
 - [Issue 54: Need to apply text-to-link conversion rules in Markdown generation](https://github.com/ESCOMP/CCPPStandardNames/issues/54)
   - Associated PR: [PR 55: Add function to apply conversion rules to generated markdown links](https://github.com/ESCOMP/CCPPStandardNames/pull/55)
     - Needs another approval before merge.
 - [PR 56: Add new standard names from NCAR idealized physics schemes](https://github.com/ESCOMP/CCPPStandardNames/pull/56)
   - On hold: Will wait for more input from Ligia and others after New Years
## New items for discussion

### How should updates to Standard Names be handled?
 - Currently there is no strict requirements for commits to the CCPP physics repository that introduce new variables with new Standard Names to add those names to the Standard Names repository.
   - [Recent example](https://github.com/ufs-community/ccpp-physics/pull/135/files?diff=split&w=1#diff-894cc0be33e0a85553f053e1e707fcf49a8a96a676edfb200a11bc5c13a8ea45)
 - There are also a number of variables in the CCPP Physics repository currently that are not in the Standard Names repository
 - Should we have an automated check for this? Where should it reside?
 - Would be easy enough to make it a code manager's responsibility (e.g. me)


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-12-11)

## Other business


## Meeting notes
