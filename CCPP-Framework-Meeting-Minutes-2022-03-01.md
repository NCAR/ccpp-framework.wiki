## Agenda

- [capgen unification](#capgen-unification)
- [Other business](#other-business)

***

## capgen unification
- ...

## Other business
- Participation from EMC: Are there any items that Chunxi and Minsuk can work on to become familiar with the system?
- [#419 (visualization of variable traversing through suite)](https://github.com/NCAR/ccpp-framework/pull/419) PR under review
    - How to future-proof this methodology?
    - Currently this work is based on the suite class in prebuild's `mkstatic.py` - therefore dependent on `ccpp_prebuild.py`
    - The suite class in `mkstatic.py` could be made independent of `ccpp_prebuild.py` (Can EMC help?)
    - The tool describes the suite as written, not as executed (i.e. it does not show unit conversions and does not know about runtime parameters - but will that be possible at all?)
- Allow writing from schemes?
    - Schemes could write out statistics using standard names such as `log_output_unit` (integer) and `do_log_output` (logical) as standard names.
    - Probably not allowed at run time