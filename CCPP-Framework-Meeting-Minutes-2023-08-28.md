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
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - No open PRs
 - No new Issues

### Standard names
 - ~~[Issue 39: gravity and the "coordinates" section](https://github.com/ESCOMP/CCPPStandardNames/issues/39)~~
   - ~~PR now open: https://github.com/ESCOMP/CCPPStandardNames/pull/45~~
     - Merged!
 - [Issue 42: Want Github Action to ensure standard names are following character rules](https://github.com/ESCOMP/CCPPStandardNames/issues/42)
   - No movement on this yet, but Mike K will work on this.
 - [PR 43: Fix typo in standard names](https://github.com/ESCOMP/CCPPStandardNames/pull/43)
   - Merged, Mike K will work on getting correction into ccpp-physics and elsewhere
 - [PR 44: Adding atmospheric composition variables for JCSDA needs](https://github.com/ESCOMP/CCPPStandardNames/pull/44)
   - Related to [Issue 46: What to do about model-specific variable names?](https://github.com/ESCOMP/CCPPStandardNames/issues/46)
 - [PR 47: ](https://github.com/ESCOMP/CCPPStandardNames/pull/47)
   - Mike K added a few comments, could use another review
 - [Issue 48: Allow for a "subsection" element in the dictionary](https://github.com/ESCOMP/CCPPStandardNames/issues/48)
   - Who will implement? This is holding up PR 44.

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-08-21)

We were still discussing the possibility of an abstract base class at the end of last week's meeting, did we need further discussion on that?

## Other business

### Notes
Attendees: Mike Kavulich, Dustin Swales, Matt Dawson, Courtney Peverly, Grant Firl, Jesse Nusbaumer, Cheryl Craig, Ligia Bernardet, Dom Heinzeller,

CCPP Framework: No new PRs

Standard names:
Merged PR #39

#44 (JCSDA needs) Subsections for model specific standard names (e.g. bin sizes for dust)
Still can’t put the same standard name in two sub folders!
Move forward w/ PR.
#47
New PR from Jesse to check standard_names.

Possibility of adding an abstract base class for aerosol/chemistry. Matt’s on leave, so we will touch base next time.
