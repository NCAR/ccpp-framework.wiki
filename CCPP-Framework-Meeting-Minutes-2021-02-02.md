## Agenda
- `capgen.py` progress
- Transition to `capgen.py`
- Other business

### `capgen.py` progress
- Working? on PR addressing #346 (ignore missing optional arguments)
    - merged
- Concern about new rule for host model provision of 'block' information:
    - Host model most provide these block details when using blocked data structures, and/or `horizontal_loop_begin`/`horizontal_loop_end` when using flat data structures
        - Possible issue with the _and_, we could end up with two (different) definitions of `horizontal_loop_begin`/`horizontal_loop_end`.
    - Need to restrict the host model to use either/or, not both

### Transition to `capgen.py`
- Updated DTC timeline and resource chart (https://docs.google.com/spreadsheets/d/1XbSF1ejYcPMrVtZtk1OSiMX-vI5srLkwEUhyAirGr8k/edit?usp=sharing) - final date for transition is April 5, 2021
- Things that need to happen for transitioning UFS to `capgen.py` (https://docs.google.com/document/d/1M3mCO3ESR9OJqLyUbQf-ahJtmfmGKilZlWaBTxsfMRk/edit?usp=sharing)
- Dictionary of standard names (https://meet.google.com/linkredirect?authuser=0&dest=https%3A%2F%2Fdocs.google.com%2Fspreadsheets%2Fd%2F1kWDC7_2sagm-PTP_tXaGyI3O3sJFK8FY9FElQbb6V3o%2Fedit%23gid%3D1778121391)
- Dom started working on the last IPD cleanup steps, and updating/simplifying the codebase
- Open PRs from Xia related to the transition to `capgen.py` (Dom to work on these)
    - Use assumed sizes for array declarations
    - Clean up grandfathered stuff (use of constants)

### Other business
- need to create issues for additional tasks in DTC statement of work:
    - automatic array transformations (e.g. k,i to i,k)
    - calculate derived variables (e.g. potential temperature from temperature and geopotential)
    - ...
- Steve will prepare the material for the meeting with Andrew & Co.
    - Feb 16
- no meeting Feb 9
