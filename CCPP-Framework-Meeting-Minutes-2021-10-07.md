## Agenda

### New business
- Removal of real vegetation/soil/slope types in CCPP
- capgen in MPAS
- Debrief of chemistry meeting

### Old business / Standing items
- Transition to capgen.py
- Dictionary of standard names

### Other business
- Metadata section in CCPP technical documentation

***

## Removal of real vegetation/soil/slope types in CCPP
- UFS used to have real vegetation/soil/slope type variables (and duplicate integer interstitial variables)
- These were removed in PRs https://github.com/ufs-community/ufs-weather-model/pull/804, https://github.com/NOAA-EMC/fv3atm/pull/388, https://github.com/NCAR/ccpp-physics/pull/730
    - Fixed https://github.com/NCAR/ccpp-physics/issues/704
    - Any follow-up work required? CCPPStandardNames repository?

## capgen in MPAS
- 

## Transition to capgen.py
- GitHub project "capgen unification" https://github.com/NCAR/ccpp-framework/projects/3
- Steve on leave until mid October
- Created a new issue to capture the work on implementing the `var_action` class
- Steve and Dom need to come up with estimated on how long the different tasks take
- Navy would like to use `capgen` in their first operational implementation, but the implementation window is closing fast (when?)
    - Dom sent an email to Alex (Oct 5) to ask about this (and about RAMS microphysics)

## Dictionary of standard names
- ...

## CCPP proposal internal JTTI funding on surface composite physics
- From discussion last week: CCPP metadata is becoming more complex, we should dedicate a section to it in the CCPP technical documentation