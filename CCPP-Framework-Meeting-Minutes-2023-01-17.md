## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
  - [notes](#GitHub-notes)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Ligia Bernardet, Cheryl Craig, Adam Harrington, Dustin Swales, Courtney Peverly, Jordan Powers, Lulin Xue, Grant Firl

## GitHub issues/PRs

 - [458: Unit converter does not handle a variable with units = 1](https://github.com/NCAR/ccpp-framework/issues/458)
   - Fix for capgen in [PR 460](https://github.com/NCAR/ccpp-framework/pull/460)
     - Approved by Dom, ready for merge?
   - Fix for ccpp_prebuild pending (Mike Kavulich working on it)

### GitHub notes

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-01-03)

- CCPP Framework job postings:
  - CIRA CCPP Framework job is posted, closing today! (https://jobs.colostate.edu/postings/117554)
  - NOAA Federal CCPP Framework job, still open? (https://www.usajobs.gov/job/696852900)

## Other business
- Updates from Courtney and Steve:
  - Adding three new metadata fields:
    - advected: boolean
    - molar_mass: float
    - input_names: list (list of possible input names to be read from input data file)
  - Also adding a new interface that returns the list of input_names for each suite variable. 

- Setting a different meeting time, so Jesse Nusbaumer can attend as well?

- NCAR's CESM Atmospheric working group will be held the week of Jan 30.  We will not be able to attend this meeting that Tuesday

### Notes
Older GitHub Issue opened by Steve
- Ready to merge into Capgen branch.
- Mike will look into opening counterpart into CCPP-prebuild.

CIRA job opening closes today.
Federal job closed on 1/10.

We still have some of Steve’s time…
Add new metadata constituents? (Advected, molar-mass, input name list -> maybe rename “variable alias something…”)
Host-model needs to know the constituents

Matt Dawson asked. Molar-mass units?

Ligia brought up a good point about coordinating the framework development.

No meeting in two weeks (1/31). Will meet next week (1/24).

