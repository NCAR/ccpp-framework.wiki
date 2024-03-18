## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Mike Kavulich, 

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [**PR 546: Merge feature/capgen into main as of 2024-03-08**](https://github.com/NCAR/ccpp-framework/pull/546)
   - Exciting!
 - [PR 523: Add support to use mpi_f08 MPI module](https://github.com/NCAR/ccpp-framework/pull/523)
   - Not ready to merge, still needs regression testing
 - [Issue 534: Change constituent properties parsed from standard name?](https://github.com/NCAR/ccpp-framework/issues/534), [Issue 535: Determine supported units](https://github.com/NCAR/ccpp-framework/issues/535), [Issue 537: CCPP Framework Updates for v7.0.0 release](https://github.com/NCAR/ccpp-framework/issues/537)
   - These are follow-up issues from last meeting's discussion, please provide feedback
 - [Issue 540: ccpp_prebuild: (re-)introduce optional attribute](https://github.com/NCAR/ccpp-framework/issues/540)
 - Updates to tech doc: [Issue 541](https://github.com/NCAR/ccpp-framework/issues/541), [Issue 544](https://github.com/NCAR/ccpp-framework/issues/544)
   - Added to [ccpp-doc issue](https://github.com/NCAR/ccpp-doc/issues/71) as well
 - [Issue 543: Remove run phase requirement from capgen](https://github.com/NCAR/ccpp-framework/issues/543)
 - [Issue 545: Follow up on formatting discussions](https://github.com/NCAR/ccpp-framework/issues/545)
 - [Issue 547: Post capgen unification: pylint code](https://github.com/NCAR/ccpp-framework/issues/547)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Issue 26: Units for relative humidity](https://github.com/ESCOMP/CCPPStandardNames/issues/26)
   - An old issue that has bubbled up new discussion, unclear if it is resolved or not
 - [Issue 57: Feedback on the meaning of: sea_ice_area_fraction_of_sea_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/issues/57)
   - Some proposal for standard name change
 - [Issue 58: Variable name changing policy and procedures](https://github.com/ESCOMP/CCPPStandardNames/issues/58)
   - Seems that we need to be more careful about checking history when proposing a name change
   - Is there a way to automate this?
 - [Issue 59: New standard names for land surface variables](https://github.com/ESCOMP/CCPPStandardNames/issues/59)
   - Draft PR: [New sub-section and standard names for land surface variables](https://github.com/ESCOMP/CCPPStandardNames/pull/60)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-02-26)

## Other business


## Meeting notes


 - What happens when UFS-dev (ufs-community) makes a change to ccpp-physics, but other models (NCAR/main) don't like it?
 - Ligia: we don't have to take in directly the changes from ufs-dev if other models disagree, but then there are


Separate out percentages and fractions from units = 1, modify rules so that fraction does not fall under 1

In rules, separate out into columns: primary units, and secondary acceptable units (these would be units for which we have automatic conversions)

In table: default in one column, alternate unit(s) in another

Michael Waxmonsky
3:01 PM
I get upset over frost on my car window.
You
3:03 PM
https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-03-11
Dustin Swales - NOAA Federal
3:37 PM
cloud fraction is often a percent!
Dustin Swales - NOAA Federal
3:40 PM
SHouldn't there be three
1- non-dim 
2- fraction
3-percent (aka fraction*100.)
Dustin Swales - NOAA Federal
3:49 PM
Not these: https://en.wikipedia.org/wiki/List_of_unusual_units_of_measurement
Grant Firl - NOAA Affiliate
3:50 PM
It's crazy how many weird units involves horses!
Dustin Swales - NOAA Federal
3:51 PM
I think we should support converting to dog years
Grant Firl - NOAA Affiliate
3:54 PM
flashes / dog year. I like it.
Ligia Bernardet - NOAA Federal
3:57 PM
Sorry, need to go. Adios.


CF conventions: not what I thought they were!