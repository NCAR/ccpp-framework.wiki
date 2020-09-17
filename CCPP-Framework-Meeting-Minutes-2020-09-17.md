## Agenda
- `cap_gen.py` progress
- transition to `cap_gen.py`
- CCPP announcements mailing list
- other business

## `cap_gen.py` progress
- ...

### Transition to `cap_gen.py`
- DTC timeline and resource chart (https://docs.google.com/spreadsheets/d/1XbSF1ejYcPMrVtZtk1OSiMX-vI5srLkwEUhyAirGr8k/edit?usp=sharing)
- things that need to happen for transitioning UFS to `cap_gen.py` (https://docs.google.com/document/d/1M3mCO3ESR9OJqLyUbQf-ahJtmfmGKilZlWaBTxsfMRk/edit?usp=sharing)
- (from two weeks ago) Xia working on assumed-size array declarations
    - several test failures and crashes
    - Dom needs to get started on this, use full compiler debug flags
- Grant's removal of GFS DDTs is ready to review - https://github.com/NCAR/ccpp-physics/pull/493
- Man's cleanup/fix of units is ready to review (draft PR)?  (see also the standard names spreadsheet below) - https://github.com/NCAR/ccpp-physics/pull/496
- Consolidation of standard names (Ligia and Grant) - https://docs.google.com/spreadsheets/d/1kWDC7_2sagm-PTP_tXaGyI3O3sJFK8FY9FElQbb6V3o/edit#gid=613941307
- Xia's renaming of `horizontal_dimension` to `horizontal_loop_extent` PR for ccpp-physics is ready to review - https://github.com/NCAR/ccpp-physics/pull/498

### CCPP announcements mailing list
- https://groups.google.com/a/ucar.edu/g/ccpp-announce/
- admins (managers): Laurie, Steve, Dom
- initial members: Linlin, Man, Ligia, Grant, Julie, Mike

### Other business
- (from last week) We need a distribution list for CCPP updates (self signup) - a classic listserv. Do we have one that we can use?
    - We can request a google group via NCAR - what's a good name? `ccpp@...` ? `ccpp-updates@...` ? `ccpp-announce@...` ? `ccpp-developers@...` ? --> `ccpp-announce@ucar.edu`
