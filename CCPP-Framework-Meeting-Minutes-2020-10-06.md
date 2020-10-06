## Agenda
- open issues for `cap_gen.py`
- other business

## Open issues for `cap_gen.py`
- what needs to be addressed so that NOAA/UFS can transition to `cap_gen.py`
- optional arguments, https://github.com/NCAR/ccpp-framework/issues/305
    - we would prefer to remove optional arguments in Fortran altogether and use the `active` attribute instead
    - check with Dave if this would work for him
    - DTC should remove optional arguments from current ccpp-physics
    - cap_gen.py has default value functionality that we could use (if variable not provided by host model)
- remove need for ending blank line for metadata, https://github.com/NCAR/ccpp-framework/issues/213
    - check that this isn't an issue for `cap_gen.py`
- machine module should be auto-generated, https://github.com/NCAR/ccpp-framework/issues/177
    - `machine.F` should remain where it is, but have it use types from `ccpp_cons`
    - this is something DTC needs to do, and we need to add missing types to `ccpp_cons`
    - currently `cap_gen.py` has a switch to define `kind_phys` only
    - we will define these types as reasonable standard types to use
- capgen always needs optional group name, https://github.com/NCAR/ccpp-framework/issues/259
    - required for transition


## Other business
- need to review https://github.com/NCAR/ccpp-framework/pull/323 again and merge if satisfied
