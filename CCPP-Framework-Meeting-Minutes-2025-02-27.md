## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Jordan Powers, Dom Heinzeller, Cheryl Craig, Soren Rasmussen, Jesse Nusbaumer, RhaeSung Kim, Courtney Peverley, Dustin Swales, Michael Waxmonsky

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

 - [Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)
   - On the back-burner

 - [Constituent index lookup #622](https://github.com/NCAR/ccpp-framework/pull/622)
   - Approved, should this go in first?

 - [Allow for differing module/file names Issue#636](https://github.com/NCAR/ccpp-framework/issues/636)
   - [Capgen in SCM: Differing source and module name #637](https://github.com/NCAR/ccpp-framework/pull/637)
     - Approved by Dom, still needs a SIMA reviewer

 - [ccpp_fortran_to_metadata.py errors out when given a file that has a constituent properties object Issue#643](https://github.com/NCAR/ccpp-framework/issues/643)

 - [Add options for pre-registered DDT names #644](https://github.com/NCAR/ccpp-framework/pull/644)
   - Approved, merge 622 then this one?

 - [Current intel compiler does not allow >255 subset arguments Issue#645](https://github.com/NCAR/ccpp-framework/issues/645)


#### Drafts

 - [Testing refactor #612](https://github.com/NCAR/ccpp-framework/pull/612)
   - Continued updates and discussion

 - [Capgen in SCM: DDT subfields into Group Caps #640](https://github.com/NCAR/ccpp-framework/pull/640)
   - Ready for review?



### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))


 - [add emissions names #86](https://github.com/ESCOMP/CCPPStandardNames/pull/86)
   - Merged.

 - [Second rules update in v1 branch, update names, update write_standard_name_table.py to allow for subsections #87](https://github.com/ESCOMP/CCPPStandardNames/pull/87)
   - Still need some discussion


## New items for discussion


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2025-02-05)


## Other business


## Meeting notes
**CCPP Framework**
- #622 - constituent index lookup
  - Needs courtney approval; she will do that today
- #637 - differing source and module name
  - Courtney to review
- Fortran_to_metadata script has issues with constituent properties ddt
  - Fix included in #644 (which also needs a Courtney review)
- Current intel compiler does not allow >255 subset arguments
  - Dustin to try Courtney’s fix, then they’ll go from there
- Testing refactor #612
  - Considering cleaning up command line interface tests (fewer of these)
  - Considering changing whether we return a comma-seperated list (current) or a newline-separated list (proposed)
    - Dom agrees that breaking into multiple lines works best
    - Michael to open a discussion
- DDT subfields in group caps (#640)
  - Builds on top of #637 - will come out of draft when that one is merged

**Standard Names**
- CCPPStandardNames renamed to ESMStandardNames!
- Continued work on https://github.com/ESCOMP/ESMStandardNames/pull/87
- Michael K reached out to Ann Tsay & hasn’t heard back yet
- Jesse chatted with Steve Goldhaber - NorESM is planning to adopt CCPP
  - Will be >1 year before they start
  - Should add someone on governance (maybe Steve!)

**Discussion**
- Dom - cleaning up extra flags in ccpp-physics; will work with Michael W
  - May have impacts to the framework
- Next week will be a standard names meeting
