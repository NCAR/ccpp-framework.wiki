## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Mike Kavulich, Dustin Swales, Matt Dawson, Jesse Nusbaumer, Cheryl Craig, Dom Heinzeller, Jordan Powers, Courtney Peverly, Lulin Xue

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - capgen PRs
   - [PR 493: Capgen cleanup](https://github.com/NCAR/ccpp-framework/pull/493)
     - Ready for re-review
   - [PR 494: Testing updates](https://github.com/NCAR/ccpp-framework/pull/494)
     - Also needs re-review?
   - [PR 495: Constituents](https://github.com/NCAR/ccpp-framework/pull/495)
     - Still needs reviews. Mike K working on one, anyone else?
 - [Issue 500: Integrate prebuild tests into capgen CI](https://github.com/NCAR/ccpp-framework/issues/500)
 - [Issue 501: Convert old python strings to f-strings](https://github.com/NCAR/ccpp-framework/issues/501)

### Standard names
 - [Issue 42: Want Github Action to ensure standard names are following character rules](https://github.com/ESCOMP/CCPPStandardNames/issues/42)
   - Have started work on this, hopefully PR soon
 - [PR 43: Fix typo in standard names](https://github.com/ESCOMP/CCPPStandardNames/pull/43)
   - Merged, Mike K will work on getting correction into ccpp-physics and elsewhere
 - [PR 47: Add CCPP metadata file standard name checking script](https://github.com/ESCOMP/CCPPStandardNames/pull/47)
   - Some unresolved discussion
 - [Issue 50: Add suffix to indicate a 3D field has an additional point above the model top](https://github.com/ESCOMP/CCPPStandardNames/issues/50)
   - Related: [PR 51 (draft): Add including_point_above_model_top suffix](https://github.com/ESCOMP/CCPPStandardNames/pull/51)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-09-25)

### Abstract classes summary document
Thanks for everyone who provided comments/suggestions so far
 - [Working towards a model-agnostic interface for chemistry, aerosol, and atmospheric models](https://docs.google.com/document/d/1mxBJWlQSdfvGzKgICPOYz-_jZeEiaCYj3pONwlGdS9s/edit#heading=h.qwcbcggihrtn)

## Other business

## Meeting notes
Issues and Pull Requests.
Framework:
#493(PR) Capgen cleanup. Ready for merge after final changes.
#494(PR) Testing update. Ready for merge.
#495(PR) Constituents. Dustin will review.
#500(Issue) prebuild tests.

Standard_names:
#41(Issue) Mike will work on this
#43(PR)
#50 Extra layers. Add extra suffix? From Dom, UKMET office is using ccpp standard names to connect JEDI to their UM.

Other items: Mike has created a document for abstract class. What to do with it once it’s flushed out? Circulate with GIANT community?
Is there an official GIANT list? No.