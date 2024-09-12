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

 - [DRAFT TO DISCUSS: Add support and testing for equivalent units PR#571](https://github.com/NCAR/ccpp-framework/pull/571)

 - [Add diagnostic object to CCPP-framework Issue#579](https://github.com/NCAR/ccpp-framework/issues/579)

 - [DRAFT TO DISCUSS - add CCPP register phase PR#582](https://github.com/NCAR/ccpp-framework/pull/582)

 - [Add constituent tendency capability PR#584](https://github.com/NCAR/ccpp-framework/pull/584)

 - [Add constituent minimum values array interface Issue#585](https://github.com/NCAR/ccpp-framework/issues/585)

 - [Return full error message from xmllint PR#586](https://github.com/NCAR/ccpp-framework/pull/586)

 - [Constituents object using wrong standard name Issue#587](https://github.com/NCAR/ccpp-framework/issues/587)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

- [Add miscellaneous atmosphere variables PR#71](https://github.com/ESCOMP/CCPPStandardNames/pull/71)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-08-29)

## Other business


## Meeting notes

**CCPP Framework**
- Diagnostic object issue
    - People to add comments
    - Courtney to add to upcoming agenda - 09/19
- Constituent tendency
    - Courtney to address review comments
- Return full error message from xmllint
    - Courtney to address Steve’s comments
- Constituents object using wrong standard name (#587)
    - Suffix for wet constituents should be “wrt_moist_air_and_condensed_water” rather than “wrt_total_mass”

**Standard Names**
- Add misc atmosphere variables (#71)
    - From JEDI
    - Waiting for Steve to chime in
    - Cheryl: rules have both “surface_*” and “*_at_surface” as options
    - Dustin: ALSO: surface is lowest model interface, there’s also a lowest model layer
    - Dom: suggests graphic in rules explaining what “interface”, “layer”, and “surface” mean
        - Dustin will make it!
    - Should we use the prefix or suffix?
        - Suffix is more consistent with the other rules for vertical levels
        - Prefix is consistent with CF conventions
    - General agreement with using the suffix “*_at_surface”
        - Dom opened [PR](https://github.com/ESCOMP/CCPPStandardNames/pull/72/files) for the rules change - can iterate on the PR


**Discussion**
- Dustin: SCM capgen effort - Hopefully will push up current state soon for collaboration