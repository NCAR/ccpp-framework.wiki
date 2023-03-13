## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Michael Kavulich, 

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - [x] [Issue 458: Unit converter does not handle a variable with units = 1](https://github.com/NCAR/ccpp-framework/issues/458)
   - Fix for capgen in [PR 460](https://github.com/NCAR/ccpp-framework/pull/460)
     - Merged
   - Fix for ccpp_prebuild done (https://github.com/mkavulich/ccpp-framework/tree/bugfix/unit_converter_1)
     - Merged
 - [Discussion 464: Code hacking (changing auto-generated CCPP code)](https://github.com/NCAR/ccpp-framework/discussions/464)
 - [PR 465: Add more unit tests for routines in common.py](https://github.com/NCAR/ccpp-framework/pull/465)

### Standard names
 - [**29**: Updates to geopotential height and reference pressure](https://github.com/ESCOMP/CCPPStandardNames/pull/29)

## New items for discussion

- Item from Jesse
  - It looks like at least in the capgen version the CCPP error message variable ("errmsg") is coded to be exactly 512 characters long.  Given that host models and physics schemes are likely to use the CCPP error message variable, does it make sense to make a new character "kind" parameter that sets the max error message length, that could then be "used" by host models and physics schemes to ensure there are no character length conflicts anywhere?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-02-27)

## Other business

### Notes
