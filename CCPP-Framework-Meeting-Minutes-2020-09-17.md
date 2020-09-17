## Agenda
- `cap_gen.py` progress
- transition to `cap_gen.py`
- CCPP announcements mailing list
- other business

## `cap_gen.py` progress
- Steve working on diagnostics
    - diagnostic information from inside physics
    - required when using NUOPC

### Transition to `cap_gen.py`
- DTC timeline and resource chart (https://docs.google.com/spreadsheets/d/1XbSF1ejYcPMrVtZtk1OSiMX-vI5srLkwEUhyAirGr8k/edit?usp=sharing)
- things that need to happen for transitioning UFS to `cap_gen.py` (https://docs.google.com/document/d/1M3mCO3ESR9OJqLyUbQf-ahJtmfmGKilZlWaBTxsfMRk/edit?usp=sharing)
- (from two weeks ago) Xia working on assumed-size array declarations
    - several test failures and crashes
    - Dom needs to get started on this, use full compiler debug flags
- Grant's removal of GFS DDTs is ready to review - https://github.com/NCAR/ccpp-physics/pull/493
- Man's cleanup/fix of units is ready to review (draft PR)?  (see also the standard names spreadsheet below) - https://github.com/NCAR/ccpp-physics/pull/496
- Consolidation of standard names (Ligia and Grant) - https://docs.google.com/spreadsheets/d/1kWDC7_2sagm-PTP_tXaGyI3O3sJFK8FY9FElQbb6V3o/edit#gid=613941307
    - gone through Statein, Stateout, Sfcprop and Coupling so far
- Xia's renaming of `horizontal_dimension` to `horizontal_loop_extent` PR for ccpp-physics is ready to review - https://github.com/NCAR/ccpp-physics/pull/498
- need to collect some of these changes in a feature/transition_to_capgen branch and send it to EMC at once (only those that don't change the answer)

### CCPP announcements mailing list
- https://groups.google.com/a/ucar.edu/g/ccpp-announce/
- email to ccpp-announce@ucar.edu
- admins (managers): Laurie, Steve, Dom
- initial members: Linlin, Man, Ligia, Grant, Julie, Mike
- we can sign up people who we know should be on the list
    - Xia
    - ...
- how do we spread the word?
    - email to GSL modeling group, send to Arun and Fanglin for distribution at EMC
    - DTC staff mailing list, MMM (invite Jimy Dudhia, Dave Gill, Michael Duda, Chris Davis, Laura Fowler)
    - note on CCPP wikis and CCPP website
    - email "usual suspects" (people who submitted PRs, people who submitted questions to gmtb-help)
    - NRL, NSSL, Vulcan (Jeremy), AER (Mike, John Henderson)
    - UFS portal: Ricky, Henrique
    - scientists who contributed code (MG, Thompson, RRTMG, RRTMGP)?
    - Ligia is volunteering!
    - how to sign up?
        - https://groups.google.com/a/ucar.edu/forum/#!forum/ccpp-announce
        - To request to join, send an email to: ccpp-announce+subscribe@ucar.edu
        - or, if one has a Google account (any flavor), there will be an "ask to join group" button on the group/forum page


### Other business
- change meeting times: skip next week, afterwards Tuesday 4pm (starting 09/29)
