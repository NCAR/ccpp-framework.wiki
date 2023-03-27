## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Ligia Bernardet, Cheryl Craig, Grant Firl, Matthew Dawson, Dustin Swales, Courtney Peverly
## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework

 - [**PR 465**: Add more unit tests for routines in common.py](https://github.com/NCAR/ccpp-framework/pull/465)
   - Approved by Dom and Steve, will merge after I commit Steve's suggestion
 - [**Issue 466**: Add new errmsg length constant to ccpp_kinds](https://github.com/NCAR/ccpp-framework/issues/466)

### Standard names
 - [**PR 29**: Updates to geopotential height and reference pressure](https://github.com/ESCOMP/CCPPStandardNames/pull/29)
 - [**PR 30**: write_standard_name_table.py doesn't work with python 3.7+](https://github.com/ESCOMP/CCPPStandardNames/issues/30)
## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-03-13)

 - Further discussion on John Michalakes's proposed changes? (https://github.com/NCAR/ccpp-physics/issues/999)

## Other business

### Notes

Issues: Courtney opened new issue to errmsg length.

Standard names repository:
#29. Related to standard_names for Geopotential height and reference pressure.

Issue for stateless schemes in the CCPP (aka Jon M’s Issue #999)
Problem: Data on the heap with multiple CCPP instances. These cases occur during initialization for some schemes.
Dustin is working on it. Stay tuned…

