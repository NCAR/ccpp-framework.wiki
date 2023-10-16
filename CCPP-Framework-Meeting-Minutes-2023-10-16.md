## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: 
Mike Kavulich,

## GitHub issues/PRs
<!-- https://github.com/NCAR/ccpp-framework/issues, https://github.com/ESCOMP/CCPPStandardNames/issues, https://github.com/NCAR/ccpp-framework/pulls, https://github.com/ESCOMP/CCPPStandardNames/pulls -->

### CCPP Framework
   - [PR 495: Constituents](https://github.com/NCAR/ccpp-framework/pull/495)
     - A few comments from Steve and myself
     - It would be nice to have some sort of documentation or presentation on how these constituents work. Or maybe even on capgen in general compared to prebuild.
 - [Issue 500: Integrate prebuild tests into capgen CI](https://github.com/NCAR/ccpp-framework/issues/500)
   - Resolved with [#494](https://github.com/NCAR/ccpp-framework/pull/494)?
 - [Issue 501: Convert old python strings to f-strings](https://github.com/NCAR/ccpp-framework/issues/501)
 - [PR 503: initialized_set_block bug fix](https://github.com/NCAR/ccpp-framework/pull/503)
   - Still waiting on tests from John Michalakes?
 - [Issue 505: feature/capgen: bug in standard_name_to_long_name (in var_props.py: 'VariableProperty' object is not subscriptable](https://github.com/NCAR/ccpp-framework/issues/505)
 - Capgen Unit Conversions: draft PRs for discussion
   - [PR 504: Feature capgen unit conversions](https://github.com/NCAR/ccpp-framework/pull/504)
   - [PR 506: NOT TO MERGE, JUST TO LOOK AT: working towards unit conversion using VarCompat object](https://github.com/NCAR/ccpp-framework/pull/506)

### Standard names
 - [Issue 42: Want Github Action to ensure standard names are following character rules](https://github.com/ESCOMP/CCPPStandardNames/issues/42)
   - Have started work on this, hopefully PR soon
 - [PR 47: Add CCPP metadata file standard name checking script](https://github.com/ESCOMP/CCPPStandardNames/pull/47)
   - Some unresolved discussion
 - [Issue 50: Add suffix to indicate a 3D field has an additional point above the model top](https://github.com/ESCOMP/CCPPStandardNames/issues/50)
   - Related: [PR 51 (draft): Add including_point_above_model_top suffix](https://github.com/ESCOMP/CCPPStandardNames/pull/51)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2023-10-02)

### Abstract classes summary document
Thanks for everyone who provided comments/suggestions so far
 - [Working towards a model-agnostic interface for chemistry, aerosol, and atmospheric models](https://docs.google.com/document/d/1mxBJWlQSdfvGzKgICPOYz-_jZeEiaCYj3pONwlGdS9s/edit#heading=h.qwcbcggihrtn)

## Other business

 - New EPIC code manager (Janet) looking to document points-of-contact for code management purposes. I volunteered myself as tribute, but we should probably have a CGD rep as well.

## Meeting notes
