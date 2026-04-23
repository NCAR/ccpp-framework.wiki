## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Cheryl Craig, Dom Heinzeller, Jesse Nusbaumer, Courtney Peverley

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

 - [Update Codee formatter to require a space after .not. and format all files that should be formatted #733](https://github.com/NCAR/ccpp-framework/pull/733)
   - Dustin will review today.
 - [Remove stub TimeSplit and ProcessSplit objects](https://github.com/NCAR/ccpp-framework/pull/736)
   - Needs reviews from Courtney and Dustin
   - Cheryl, have we responded to Steve's concerns?
     - Dom - Yes, and we might still go through and remove it even if Steve disagrees.
     - Courtney - We'll chat with him at the meeting on Monday and listen to his concerns.
     - Multiple people agree that we need to clear out stub code as it becomes operational, and that
       we just don't have the time to fully implement this functionality, even if it is a good idea (at least in the abstract).
 - [Cleanup: remove unused directories logging/* and stub/*](https://github.com/NCAR/ccpp-framework/pull/738)
   - Dom - These files were never used or modified after the original commit, so should be removed.
   - Needs reviews from all host model groups.

- [Simplification of ccpp-framework code](https://github.com/NCAR/ccpp-framework/issues/737)
   - Courtney - My vote is to hold off on this effort until capgen is fully working in the SCM.
- [Create final tag for ccpp-prebuild and freeze/remove the code?](https://github.com/NCAR/ccpp-framework/issues/739) 

### Drafts/On Hold

 - [New test to demonstrate GNU failure #689](https://github.com/NCAR/ccpp-framework/pull/689)
   - Associated issue: [Unallocated fields passed into Group Caps #690](https://github.com/NCAR/ccpp-framework/issues/690)
 - [DRAFT FOR DOM: Feature/capgen_for_fuji #718](https://github.com/NCAR/ccpp-framework/pull/718)

### Post-hackathon discussion
 - Successfully removed the "debug" test, which wasn't doing anything.  There was also additional cleanup work done.
 - Made progress on getting all of the tests to pass, but ran into additional errors that will need work.

## [Capgen project board](https://github.com/orgs/NCAR/projects/110/views/1)
* No new issues/PRs

## New items for discussion

 - Dom - Will be giving the CCPP "history" talk at the CCPP-physics meeting two weeks from yesterday.
 - Dom - NRL is discussing the application of Codee to all of the physics schemes.  This would improve the physics code, but could take a lot of work.
   - Cheryl - NCAR's CSF might apply an NCAR-wide formatting standard, will this be an issue?
     -Dom - No, as they likely won't enforce a specific format, and even if they do NRL and NOAA can just say no.

<!--
- Issue backlog/triage
None this week, will revisit next time
-->


## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-04-02)


## Other business

## Meeting notes

