## Agenda

- [capgen unification](#capgen-unification)
- [Other business](#other-business)

***

## New member
- Mike Kavulich (NCAR DTC) is joining the "big wonderful CCPP family" - welcome!

## capgen unification
- One outstanding pull request for CCPP framework (capgen, #434) adding unit/system tests for automated unit conversions
    - PR review is there, Dom will work on it

## Other business
- SIMA review at NCAR has started (this includes CCPP)
    - From the DTC side, Ligia, Grant, Mike E., Mike K., will participate in the review; maybe also Dom
    - Further information: https://wiki.ucar.edu/display/SIMA
- Ufuk and Dom made good progress on calling CCPP from the CMEPS mediator, related CCPP framework PR #439 is currently in draft mode
    - Ufuk can now reproduce the fluxes from the FV3 atmospheric model in the CMEPS mediator
- Demo of #419 (visualization of variable traversing through suite)
    - Still work in progress, due in June 2022 (part of DTC's statement of work)
    - Good discussion around potential future use, current wishlist:
        - highlight unit conversions, array transformations, ...
        - compare the flow of two variables through a suite
        - persistence of variables
- Debrief from aerosol-chemistry workshop
    - Implementation wasn't discussed, therefore little information for us now
    - If abstract types are required, then capgen is needed (ccpp_prebuild can't handle those?)

