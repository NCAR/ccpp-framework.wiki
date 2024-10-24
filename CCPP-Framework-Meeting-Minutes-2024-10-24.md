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

 - [Add CCPP register phase PR#582](https://github.com/NCAR/ccpp-framework/pull/582)
   - Some reviews waiting to be addressed

 - [Add constituent tendency capability PR#584](https://github.com/NCAR/ccpp-framework/pull/584)
   - Has two approvals, needs re-review from @mwaxmonsky

 - [capgen host model DDT problem Issue#589](https://github.com/NCAR/ccpp-framework/issues/589)
   - [Added test using a DDT host object to pass information #591](https://github.com/NCAR/ccpp-framework/pull/591)
     - Mike gave a review, brought up question about xmllint (see below)

 - [Amend offline_check_fortran_vs_metadata.py to log what it has checked Issue#592](https://github.com/NCAR/ccpp-framework/issues/592)

 - [Fortran parsing error Issue#593](https://github.com/NCAR/ccpp-framework/issues/593)

 - [Unit conversion bug when variable is used by two different schemes (with different units) Issue#594](https://github.com/NCAR/ccpp-framework/issues/594)

 - [Make full constituents object available via metadata Issue#597](https://github.com/NCAR/ccpp-framework/issues/597)

 - [xmllint missing from CI jobs Issue#601](xmllint missing from CI jobs)
    - Do we want xmllint to be opt-in or opt-out?
      - Draft PR: https://github.com/NCAR/ccpp-framework/pull/602

 - [Bugfix for auto transforms PR#604](https://github.com/NCAR/ccpp-framework/pull/604)
   - Some CI failures, they seem familiar...

#### Drafts

 - [DRAFT TO DISCUSS: Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

## New items for discussion

* How to handle schemes that are called multiple times, but with different inputs?
    - One possible solution: syntax like `<scheme name_of_fruit="orange">eat_fruit</scheme>` and `<scheme name_of_fruit="apple">eat_fruit</scheme>`
* Capgen documentation!
* Python support
    - https://github.com/NCAR/ccpp-framework/discussions/605
* Standard Names governance
* Supported units
  - The question has come up again: what units should we support in CCPP framework?
  - https://github.com/NCAR/ccpp-framework/issues/603

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-10-10)

## Other business

## Meeting notes

**CCPP Framework**

**Standard Names**

**Discussion**
