## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes] Michael W. and Courtney to be added as CODEOWNERS to ccpp-framework

***
Attendees: 
Mike Kavulich, Grant Firl, Courtney Peverley, Ligia Bernardet, Jesse Nusbaumer, Lulin Xue, Michael Waxmonsky, Jordan Powers, Matt Dawson

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [PR 504: Feature capgen transforms](https://github.com/NCAR/ccpp-framework/pull/504)
   - Ready to merge?
 - [PR 512: Add debug switch to capgen (perform variable allocation checks etc)](https://github.com/NCAR/ccpp-framework/pull/512)
   - Ready to merge?
 - [PR 517: CCPP-physics Issue #127 Fix](https://github.com/NCAR/ccpp-framework/pull/517)
   - Apologies for slow merge, did not realize this wasn't done before Christmas break
   - will merge after meeting
 - [PR 519: ](https://github.com/NCAR/ccpp-framework/pull/519)
   - Needs one more review - Grant TODO
   - Associated issue; [Issue 520: ccpp_prebuild.py: add capability to use chunks of contiguous arrays in the run phase](https://github.com/NCAR/ccpp-framework/issues/520)
 - [Issue 521: Add check to disallow usage of horizontal_dimension in the run phase](https://github.com/NCAR/ccpp-framework/issues/521)
   - Necessary for capgen and prebuild?
   - Courtney to discuss with Dustin and Dom

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Issue 54: Need to apply text-to-link conversion rules in Markdown generation](https://github.com/ESCOMP/CCPPStandardNames/issues/54)
   - Associated PR: [PR 55: Add function to apply conversion rules to generated markdown links](https://github.com/ESCOMP/CCPPStandardNames/pull/55)
     - Needs another approval before merge.
 - [PR 56: Add new standard names from NCAR idealized physics schemes](https://github.com/ESCOMP/CCPPStandardNames/pull/56)
   - Needs more discussion
   - 
 - [Issue 57: Feedback on the meaning of: sea_ice_area_fraction_of_sea_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/issues/57)

## New items for discussion

 - Does the init-phase of the CCPP assume that model grid information is (or is not) available at that time?
   - This is not explicitly assumed, although SCM and FV3 physics_init phases are called after the grid is available.
   - It would be good to make this explicit in the docs for host models.
   - Can we introduce a new CCPP phase that can be used before the grid is known? (asked by Jesse N. - will start an issue)
 - Timelines for PR reviews
   - Email reminders from Repo manager?
 - [Discussion 518: Setting error codes other than 1?](https://github.com/NCAR/ccpp-framework/discussions/518)
   - Jesse N: can also use standard IOSTAT codes (don't re-use codes that are already Fortran standard)
   - Cheryl C: errmsg can also be used to differentiate when there are repeats (i.e. this error was from an ALLOCATE statement, READ, etc.)
   - Example for Intel: https://www.cis.uoguelph.ca/~wgardner/intel_docs/compilers/compiler_f/main_for/bldaps_for/common/bldaps_rterrs.htm
   - https://www.intel.com/content/www/us/en/docs/fortran-compiler/developer-guide-reference/2023-0/list-of-runtime-error-messages.html

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-12-18)

## Other business

 - flashes / 5 min unit issue

## Meeting notes
