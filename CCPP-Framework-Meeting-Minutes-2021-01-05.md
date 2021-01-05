## Agenda
- `capgen.py` progress
    - Advection feature (w/ NRL)
    - Organization for code modularity (e.g., diagnostic code)
- Transition to `capgen.py`
- Other business

### `capgen.py` progress
- Need plan yet how to handle optional arguments (Dom to reach out to developers - EMC, GSL, Robert & Dustin, Phil, NRL)
- DTC needs to develop a mechanism to avoid using the `field_table` - use an internal field table approach, similar to the internal input file? --> Dom to create issue in UFS

### Transition to `capgen.py`
- Updated DTC timeline and resource chart (https://docs.google.com/spreadsheets/d/1XbSF1ejYcPMrVtZtk1OSiMX-vI5srLkwEUhyAirGr8k/edit?usp=sharing)
- Things that need to happen for transitioning UFS to `capgen.py` (https://docs.google.com/document/d/1M3mCO3ESR9OJqLyUbQf-ahJtmfmGKilZlWaBTxsfMRk/edit?usp=sharing)
- `timestep_init` and `timestep_final` implementation will be merged mid January
- Transition at the end of February
- Dictionary of standard names:

### Other business
- Physics interoperability / shared code - example NoahMP
    - error handling