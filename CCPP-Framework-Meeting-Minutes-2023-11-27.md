## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Mike Kavulich,

## Main discussion topic: NCO compliance issues

Issue: https://github.com/ufs-community/ccpp-physics/issues/134

AQM operational implementation of CCPP was rejected due to runtime failures when the gfortran `-check all` compilation flag is used. This is required for compiling in DEBUG mode as specified on page 19 of the [latest NCO standards document](https://www.nco.ncep.noaa.gov/idsb/implementation_standards/ImplementationStandards.v11.0.0.pdf). Grant provided an example of this failure based on his tests:

```
242: forrtl: severe (408): fort: (8): Attempt to fetch from allocatable variable JINDX1_AER_LOCAL when it is not allocated
242:
242: Image              PC                Routine            Line        Source
242: fv3.exe            000000000BD11D1F  Unknown               Unknown  Unknown
242: fv3.exe            0000000008DF5EAC  ccpp_fv3_gfs_v15p        3008  ccpp_FV3_GFS_v15p2_time_vary_cap.F90
242: fv3.exe            00000000084AEA76  ccpp_fv3_gfs_v15p         160  ccpp_FV3_GFS_v15p2_cap.F90
242: fv3.exe            0000000008109201  ccpp_static_api_m         233  ccpp_static_api.F90
242: fv3.exe            00000000081010D1  ccpp_driver_mp_cc         108  CCPP_driver.F90
242: fv3.exe            00000000042B0F3E  atmos_model_mod_m         762  atmos_model.F90
242: fv3.exe            0000000003C8ECBC  module_fcst_grid_         764  module_fcst_grid_comp.F90
```

 - A fix that is likely not CCPP-compliant, so probably will be specific to this release branch, can be found here: https://github.com/ufs-community/ccpp-physics/pull/132

 - Possibly related to https://github.com/NCAR/ccpp-framework/issues/513

 - How are we only finding out about this now? Is debug mode not tested in the regression tests? Is it specific to some operational settings? How can we avoid problems like this in the future?

## Secondary discussion topic: failing CI tests
 - Grant is testing a fix: looks like it was due to outdated/deprecated python features in CI test script?

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
 - [PR 495: Constituents](https://github.com/NCAR/ccpp-framework/pull/495)
   - Looks almost ready! Just waiting on some final requested changes from Dom.
 - [PR 504: Capgen Transforms](https://github.com/NCAR/ccpp-framework/pull/504)
   - Looks like CI tests are failing?
 - [Issue 511: Implement CI for ccpp_track_variables.py](https://github.com/NCAR/ccpp-framework/issues/511)
   - Assigned myself, I would like to postpone until after capgen is merged to main branch.
 - [PR 512: Add debug switch to capgen (perform variable allocation checks etc) - OPEN FOR DISCUSSION](https://github.com/NCAR/ccpp-framework/pull/512)
 - [Issue 513: Should capgen support pointer metadata?](https://github.com/NCAR/ccpp-framework/issues/513)

### Standard names
 - [Issue 42: Want Github Action to ensure standard names are following character rules](https://github.com/ESCOMP/CCPPStandardNames/issues/42)
   - [PR 52: Fix invalid standard names, add standard name checking script and github action](https://github.com/ESCOMP/CCPPStandardNames/pull/52)
     - Still needs one more review before merge
 - [Issue 50: Add suffix to indicate a 3D field has an additional point above the model top](https://github.com/ESCOMP/CCPPStandardNames/issues/50)
   - Related: [PR 51 (draft): Add including_point_above_model_top suffix](https://github.com/ESCOMP/CCPPStandardNames/pull/51)
   - Still waiting on more discussion? 

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-11-13)


## Other business


## Meeting notes
