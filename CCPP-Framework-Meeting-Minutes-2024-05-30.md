## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Mike Kavulich, 

**JESSE WILL BE TAKING NOTES**

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [Constituent updates #549](https://github.com/NCAR/ccpp-framework/pull/549)
    * Running UFS regression tests now, emailed code managers about getting the PR into the testing queue.

 - [Edge case for "none" unit conversions Issue#567](https://github.com/NCAR/ccpp-framework/issues/567)
    * Should be straightforward to fix.
 - [Remove requirement that suite files begin with "suite_" Issue#568](https://github.com/NCAR/ccpp-framework/issues/568)
    * Dustin:  This should be labeled “capgen unification”
    * Cheryl:  Why remove this requirement?
       *  Michael K.:  This was a long discussion in NOAA, but basically the problem is that the suite names were getting too long and difficult to manage/keep up-to-date.
       *  The Presentation on this topic in relation to the UFS can be found [HERE](https://docs.google.com/presentation/d/1FYnos24J7URI-3Gw8dSc3FR_e4yZvJ7h/edit#slide=id.p1).
    * A host model can still used “suite_” in their SDF names, it just isn’t required anymore (instead host models can name their files whatever they want).

 - [Remove requirement that suite definition file names begin with "suite_" PR#569](https://github.com/NCAR/ccpp-framework/pull/569)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Add water variables PR#69](https://github.com/ESCOMP/CCPPStandardNames/pull/69)

## New items for discussion
- (NCAR SEs) - Possibility of a "register" or "preinit" phase?
  *  Dustin:  Would this require a new hook/API into the host model?
  *  Jesse: I think so, but sadly not the expert on that front.
  *  Dustin will chat with Courtney/Dom/Steve on how this would work
  *  Will NOT be implemented in pre-build.
  *  Would be optional for host models unless they wanted to implement runtime (dynamic) constituents.

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-05-20)

## Other business

## Meeting notes
