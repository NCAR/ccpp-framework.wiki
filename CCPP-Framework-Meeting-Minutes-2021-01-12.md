## Agenda
- `capgen.py` progress
- Transition to `capgen.py`
- Other business

### `capgen.py` progress
- Need plan yet how to handle optional arguments (Dom to reach out to developers - EMC, GSL, Robert & Dustin, Phil, NRL)
- DTC needs to develop a mechanism to avoid using the `field_table` - use an internal field table approach, similar to the internal input file?

### Transition to `capgen.py`
- Updated DTC timeline and resource chart (https://docs.google.com/spreadsheets/d/1XbSF1ejYcPMrVtZtk1OSiMX-vI5srLkwEUhyAirGr8k/edit?usp=sharing)
- Things that need to happen for transitioning UFS to `capgen.py` (https://docs.google.com/document/d/1M3mCO3ESR9OJqLyUbQf-ahJtmfmGKilZlWaBTxsfMRk/edit?usp=sharing)
- `timestep_init` and `timestep_final` implementation were merged into the repository last week
- Dictionary of standard names:
    -  https://meet.google.com/linkredirect?authuser=0&dest=https%3A%2F%2Fdocs.google.com%2Fspreadsheets%2Fd%2F1kWDC7_2sagm-PTP_tXaGyI3O3sJFK8FY9FElQbb6V3o%2Fedit%23gid%3D1778121391
- Is the `active` attribute implementation in `ccpp_prebuild.py` a good one, or the implementation in `capgen.py`? What is the best way forward?
    - current implementation in ccpp_prebuild.py: https://ccpp-techdoc.readthedocs.io/en/latest/

### Other business
- Physics interoperability / shared code - example NoahMP
