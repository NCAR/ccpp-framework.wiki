## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Dom Heinzeller, RhaeSung Kim, Jesse Nusbaumer, Cheryl Craig, Dustin Swales, Courtney Peverley

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs
 - [Update file_utils.py: fix evaluation of fmove #745](https://github.com/NCAR/ccpp-framework/pull/745)
   - resolves [#748](https://github.com/NCAR/ccpp-framework/issues/748)

   - Needs two more approvals
 - [Bug fix in scripts/fortran_tools/parse_fortran.py for parsing character variable declarations #750](https://github.com/NCAR/ccpp-framework/pull/750)
   - Needs two more approvals

### Issues
 - [capgen: case-sensitivity when comparing metadata to Fortran #746](https://github.com/NCAR/ccpp-framework/issues/746)
 - [capgen: dimension specifier foo(N) is not the same as foo(1:N) in Fortran code #747](https://github.com/NCAR/ccpp-framework/issues/747)
 - [capgen Fortran parser does not accept internal DDTs as part of a registered DDT #749](https://github.com/NCAR/ccpp-framework/issues/749)
 - [capgen: Add capability and test for passing mpi communicator as a flat field #751](https://github.com/NCAR/ccpp-framework/issues/751)

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
 - [DRAFT FOR DOM: Feature/capgen_for_fuji #718](https://github.com/NCAR/ccpp-framework/pull/718)

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
* Capgen issues discussed above; Is this still a useful way to track progress?

## New items for discussion
- Trim down CCPP framework invite list
  - Done, responses are trickling in
- (Courtney & Dom) How best to continue development of Dustin's GNU bug branch

<!--
- Issue backlog/triage
None this week, will revisit next time
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-04-30)


## Other business

## Meeting notes
- Update file_utils.py: fix evaluation of fmove (#745)
  - Needs review from Courtney, Dustin
- Bug fix in scripts/fortran_tools/parse_fortran.py for parsing character variable declarations (#750)
  - Needs reviews as well
  - Dustin had got around this in the SCM with [this](https://github.com/NCAR/ccpp-scm/pull/621/files#diff-5994de5c9d95afb3b36fb38221620013f423d112dc376531b44776ad949fac54L43)

- Issues:
  - Dom encountered new issues getting capgen into NEPTUNE
    - Has fix for the MPI and internal DDT issues (same fix)

- Do we still look at the project board?
  - It’s not up to date, which is problematic
  - People agree that it’s useful

- [Capgen presentation](https://docs.google.com/presentation/d/1eOakAkfDyXfgAr7sEcPO_X-5ONo76vGSLJ1ttiWhCg4/edit) at physics meeting debrief
  - Seemed to go well
  - People learned a lot from Dom’s history
  - Seemed to be received well; people were engaged
  - Lisa asked about 3D physics - something that we can’t really handle but can feasibly integrate into host models

- Dom’s feeling like we need a redesign
  - Working on a new version of capgen
  - SIMA folks are fine with this if it works and seems like a good design
  - Some concerns about resorting to redesigns when things get hard
  - Dustin has sunk a lot of time into things and feels like there’s not a clean way forward
  - Cheryl is concerned about NCAR abandoning the CCPP if we don’t unify (internal concerns)
  - How can NCAR help current capgen while Dom works on his version of capgen?
    - We need it to work in SCM to show it can work
    - NCAR folks can keep working on current capgen in the meantime (starting with getting the DDT mods to work in CAM-SIMA)
  - Dom to share his overall design document; and will share the code when it passes all the tests

We will meet next week; Mike will be out of town