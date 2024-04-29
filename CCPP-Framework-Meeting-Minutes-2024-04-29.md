## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Mike Kavulich, 


## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))
 - [PR 549: Constituent updates](https://github.com/NCAR/ccpp-framework/pull/549)
   - Waiting for re-review from Steve, Michael
 - [Issue 553: Rethink CCPP framework development cycle and branch structure](https://github.com/NCAR/ccpp-framework/issues/553)
   - Still needs discussion/decision
 - [PR 555: Cleanup, adding unit tests for ccpp_track_variables.py, activate "chunked data" CI test, add missing MPI target in src/CMakeLists.txt](https://github.com/NCAR/ccpp-framework/pull/555) (includes now-closed #556)
   - Approved, waiting for testing
 - [PR 558: Add script to check fortran vs metadata without a host model](https://github.com/NCAR/ccpp-framework/pull/558).
   - Waiting for re-review from Steve


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))
 - [Issue 57: Feedback on the meaning of: sea_ice_area_fraction_of_sea_area_fraction](https://github.com/ESCOMP/CCPPStandardNames/issues/57)
   - I still need to update this with latest discoveries about inconsistent use
 - [Issue 63: Dealing with unusual units](https://github.com/ESCOMP/CCPPStandardNames/issues/63)
   - Updated with more questions; found some points in CF conventions that need clarification
 - [PR 67: Use of plural for _in_atmosphere_layer](https://github.com/ESCOMP/CCPPStandardNames/issues/67)
   - This might be against CF conventions
 - [PR 68: Need a versioning system](https://github.com/ESCOMP/CCPPStandardNames/issues/68)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-04-01)

## Other business

## Meeting notes

**CCPP Framework**
- Michael K added to development cycle [issue](https://github.com/NCAR/ccpp-framework/issues/553)
- Michael W [discussion](https://github.com/NCAR/ccpp-framework/discussions/560) on using external library for fortran parsing
  - People to chime in asynchronously
  - Michael W - would prefer to make sure it _could_ work before asking people to install things for us
- New issues
  - [#557](https://github.com/NCAR/ccpp-framework/issues/557) - python 3.12 bug with string representation of OrderedDict
    - Courtney to change the tests to return keys/values to compare to instead of string representation of OrderedDict
  - [#559](https://github.com/NCAR/ccpp-framework/issues/559) - runtime-only variables not being promoted/allocated correctly
    - Courtney has fix and will issue a PR when more fully tested
  - [#561](https://github.com/NCAR/ccpp-framework/issues/561) - multi-instance in framework
    - unclear how this connects to the navy's recent scheme solution (Dom to look into)

**Standard Names**
- Issue [#63](https://github.com/ESCOMP/CCPPStandardNames/issues/63) - dealing with unusual units
  - Jesse - natural log of air pressure at interfaces/midpoints (not a vertical coordinate)
  - Michael K to proceed with original proposition ("other")
- Issue [#67](https://github.com/ESCOMP/CCPPStandardNames/issues/67) - use plural for _in_atmosphere_layer
  - Michael K recommended sticking with CF conventions and using _in_atmosphere_layer (no plural)
    - Jesse is convinced
    - Cheryl - does this mean we should revisit at_interfaces?
      - Jesse - “at_interfaces” parallels “at_top_interfaces”, which is necessary to distinguish from “at_top_interface”

**Discussion**
- Cheryl would like to revisit [Issue 553: Rethink CCPP framework development cycle and branch structure](https://github.com/NCAR/ccpp-framework/issues/553) in a coming meeting (when we have broader representation)
  - Michael K to bring up in DTC meeting
  - SIMA SEs to discuss Michael K's proposal internally as well