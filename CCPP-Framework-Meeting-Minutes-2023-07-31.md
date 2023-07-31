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
 - [Issue 472: Capgen constituents object needs public interface for minimum value array](https://github.com/NCAR/ccpp-framework/issues/472)

### Standard names
 - [Issue 39: gravity and the "coordinates" section](https://github.com/ESCOMP/CCPPStandardNames/issues/39)
   - I added some thoughts, I'd appreciate someone with a bit more knowledge of variable gravity to chime in
 - [PR 40: adding filename for micm](https://github.com/ESCOMP/CCPPStandardNames/pull/40)
   - Converted to a draft, will look for the full PR once MICM things are finalized
 - [Issue 41: CCPP metadata file standard name checking tool](https://github.com/ESCOMP/CCPPStandardNames/issues/41)
 - [Issue 42: Want Github Action to ensure standard names are following character rules](https://github.com/ESCOMP/CCPPStandardNames/issues/42)
   - No movement on this yet, but Mike K will work on this.
 - [PR 43: Fix typo in standard names](https://github.com/ESCOMP/CCPPStandardNames/pull/43)
   - Merged, Mike K will work on getting correction into ccpp-physics and elsewhere
 - [PR 44: https://github.com/ESCOMP/CCPPStandardNames/pull/44](https://github.com/ESCOMP/CCPPStandardNames/pull/44)

## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-07-10)

## Other business

### Notes
Attendees: Mike Kavulich, Courtney Peverly, Ligia Bernardet, Dustin Swales, Jesse Nusbaumer, Cheryl Craig, Michael Waxmonsky, Cheryl Craig, Fanglin Yang, Grant Firl, Lulin Xue, Jordan Powers

Framework repository:
No new open PRs
Capgen testing
New issue from Jesse.

Standard names repository:
#39 Issue from Jesse. Gravity and the “coordinates” section. What to do next?
From Grant, should we support two gravity interstitials? Constant and 2d?
Spatially-varying gravity?

#40, Issue for MCIM. Moved to draft PR

#41 Filename standard name checking tool. Jesse will do it at some point, probably a few months

#42 Standard name checking tool for character rules. Mike K is on it.

#43 Fix typo in standard name. Merged, more changes to physics coming, from Mike K.

#44 New PR from Jerome Barr. More variables for JCSDA.
From Cheryl, “should we have section for host-model specific names?”
From Grant, “Add attribute to variables, for which models use this variable”
From Matt, “Also possible that host-specific names could be used across models (e.g. dust bin #1 => GOCART aerosol dust bin #1)”
From Cheryl, “we need to stop kicking the can on addressing this”
From Ligia, “Emphasize that this pertains to host-model specific naming conventions”
We will discuss this at the CCPP visioning workshop.

On CCPP Visioning Workshop.
Agenda coming out this week.

From Ligia. Recent discussion, high-level, on collaboration between NOAA/NCAR with respect to coupling. There was a broader wrap-up meeting last Friday afternoon. Not much feedback/take-aways wrt CCPP. Need to keep nurturing this relationship. 

Testing in framework. No more python
For Dustin, find out the minimum Python version for the framework.

