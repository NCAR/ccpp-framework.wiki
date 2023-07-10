## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Mike Kavulich, Courtney Peverly, Jordan Powers, Matt Dawson, Ligia Bernardet, Dustin Swales, Jesse Nusbaumer, Cheryl Craig, Michael Waxmonsky, Dom Heinzeller

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - No open PRs!
 - [Issue 471: Update capgen testing](https://github.com/NCAR/ccpp-framework/issues/471)

### Standard names
 - [Issue 39: gravity and the "coordinates" section](https://github.com/ESCOMP/CCPPStandardNames/issues/39)
   - I added some thoughts, I'd appreciate someone with a bit more knowledge of variable gravity to chime in
 - [PR 40: adding filename for micm](https://github.com/ESCOMP/CCPPStandardNames/pull/40)
   - This needs some more description/explanation
   - Because there may need to be more changes before MICM is fully working, convert this to a draft for now.
 - [Issue 41: CCPP metadata file standard name checking tool](https://github.com/ESCOMP/CCPPStandardNames/issues/41)
 - [Issue 42: Want Github Action to ensure standard names are following character rules](https://github.com/ESCOMP/CCPPStandardNames/issues/42)
   - No movement on this yet, but Mike K will work on this.
 - [PR 43: Fix typo in standard names](https://github.com/ESCOMP/CCPPStandardNames/pull/43)
   - Already approved, Mike K will merge and then work on getting correction into ccpp-physics and elsewhere

## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-06-26)

## Other business

CCPP Framework Meeting Notes (07/10/2023)

Should we meet over the next two weeks? Mtg in Madison next week, UFS workshop the week after? NO. We will meet in three weeks.

Framework repository 
No open PRs into ccpp-framework
#471. New Issue for Courtney wrt more testing. Pylib okay? Travis CI test? (Old…). Formatter for python? Code styles compliancy. https://black.readthedocs.io/en/stable/the_black_code_style/current_style.html One or two CI tests? One for ccpp-prebuild? One for capgen?
From one big to three small PRs into Capgen branch.

Standard Names repository
#39. Definitions for gravity. From Mike, probably need to move to two gravitational interstitials, one constant, one varying w/ height.
#40. Add filename for MICM. Waiting.
#41 metadata file standard_name checking tool. From Jesse, NCAR wants it and will eventually work on it. Not sure when.
#42 Github action to check standard names. Mike K. Is on it.
#43 Typo in standard names. Straightforward. Ready to merge.

### Notes

