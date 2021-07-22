## Agenda

- GNU-10 compatibility
- Update on standard names
- Transition to capgen.py
- Standardized way to read tabulated data in CCPP schemes?

## GNU-10 compatibility
- GNU 10 much stricter w.r.t. argument mismatches, so far we had to add compiler flags to turn them into warnings (bad)
    - ...

## Dictionary of standard names
- What is left to do in order to merge
    - https://github.com/ESCOMP/CCPPStandardNames/pull/13
    - https://github.com/ESCOMP/CCPPStandardNames/pull/14
    - #13 ready, #14 still has a few comments that need to be addressed
- Host model PRs:
    - ccpp-physics: https://github.com/NCAR/ccpp-physics/pull/687 (will be merged with fv3atm PR)
    - UFS/fv3atm: https://github.com/NOAA-EMC/fv3atm/pull/337 (will be added to commit queue for next 2-3 weeks)
        - only few comments from Moorthi so far
    - SCM: https://github.com/NCAR/ccpp-scm/pull/269 (can be merged anytime after ccpp-physics PR)
    - currently scheduled for July 27
- PRs: everyone who opened comments to check and resolve conversations, then approve if satisfied

## Transition to capgen.py
- Debrief from last week's various meetings:
    - Email to lab directories triggered several conversations, not only on transition to capgen but also on repository management
    - NCAR is committed to ccpp framework/capgen as part of SIMA, but investment is low (Steve working unfunded, no strict timeline)
- Issues/Questions:
    - There is no management to coordinate the work between NOAA end NCAR
    - Is there a gap in funding and personal to get capgen working in the UFS with the required capabilities?
    - Dom can start working on the code from end of July (after CIRES ASA season)

## Standardized way to read tabulated data in CCPP schemes?
- Need to wait until Andrew shows up again
- Invited Andrew, Matt, Jimy to the meeting

## Other business
- GFDL dycore without physics - JEDI
    - JEDI wants to compile dry core without any physics
    - dev/eemc now has a CCPP/NCEPLIBs dependency
    - CESM only pulled out the dycore routines, not the driver (atmosphere.F90), which allowed them to avoid the dependency on the physics data types etc
    - Turns out JEDI is doing the same
    - Dom is creating a branch of dev/emc for JCSDA that turns off all physics, see https://github.com/NOAA-EMC/GFDL_atmos_cubed_sphere/pull/57
- UFS R2O project year 3
    - Proposal process for money from July 2022
    - Now: collection of priorities to provide to project leads (CCPP: Rocky, Arun)
    - Brainstorming of possible work, needs prioritization:
        - Make physics/CCPP GPU-compliant (expanding on GSL’s DDRF).
        - Fixing the problem with surface composites
        - 3D physics - how will this be handled now that needs are arising
        - Requirements gathering and development of CCPP Framework
        - ESMF-NUOPC cap generator for CCPP
        - capgen unification
