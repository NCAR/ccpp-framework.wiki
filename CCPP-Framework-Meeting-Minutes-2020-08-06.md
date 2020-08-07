## Agenda
- transition to `cap_gen.py`
- NRL collaboration
- ccpp-standalone
- other business

### Transition to `cap_gen.py`
- DTC timeline and resource chart (https://docs.google.com/spreadsheets/d/1XbSF1ejYcPMrVtZtk1OSiMX-vI5srLkwEUhyAirGr8k/edit?usp=sharing)
- things that need to happen for transitioning UFS to `cap_gen.py` (https://docs.google.com/document/d/1M3mCO3ESR9OJqLyUbQf-ahJtmfmGKilZlWaBTxsfMRk/edit?usp=sharing)
- CCPP dependencies PRs: https://github.com/ufs-community/ufs-weather-model/pull/180

### NRL collaboration
- Alex and Matus currently updating to latest `ccpp_prebuild.py` in NCAR master
- potential issue with module level data used in the auto-generated static API

### ccpp-standalone
- Should we create a ccpp-standalone repository that contains a toy model to drive (and test!) ccpp-framework and ccpp-physics?
- Better to add a testing harness (dummy host model) to ccpp-framework, see https://github.com/NCAR/ccpp-framework/issues/319 
