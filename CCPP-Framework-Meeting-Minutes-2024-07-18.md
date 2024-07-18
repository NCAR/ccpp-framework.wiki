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

 - [Use absolute paths for dependencies PR#576](https://github.com/NCAR/ccpp-framework/pull/576)

 - [Concatenate errors found during parsing Issue#578](https://github.com/NCAR/ccpp-framework/issues/578)

### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

*None*

## New items for discussion
 - Rules for merging to develop? How many approvals and from whom?

### Approvals
 - **Option 1:** One approval each from NCAR (SIMA) and DTC (UFS)
   - **Option 1b: Also Navy (NEPTUNE)?**
 - **Option 2:** Same as 1, but person who opened PR can "self-approve" 
 - **Option 3:** Two/Three/## approvals total

### Merging
 - **Option 1:** Merge by PR author once approvals are met and all tests are passing
 - **Option 2:** Merge by code manager once approvals are met and all tests are passing
 - **Option 3: Either 1 or 2**

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-07-11)

## Other business
 - Draft for  "Development Workflow" wiki page here: https://docs.google.com/document/d/1iMh_iKsUrB_mOMF6lGkFggG85JV62NFkTjKJboqWvV8/edit Please offer comments/suggestions!

## Meeting notes
**CCPP Framework**
- Equivalent units (Dustin)
  - Dustin hasn’t gotten around to it
  - Needs some prebuild changes
- Use absolute paths for dependencies
  - Capgen context: CCPP datatable XML allows host model to see what the CCPP requires (dependencies, variables, etc) so the host can parse it
  - waiting on approval from Dom

**Discussion**
- Rules for merging into “develop”
  - Approval:
    - Settled on option 1b (at least one approval from each model - SIMA, UFS, NEPTUNE (no self-approvals)
      - Cheryl: will need to get Dom’s feedback on whether his approval is always necessary (he’s the only one from Neptune)
      - Grant: maybe Dom only approves when we merge to main?
- Merging:
  - Different rules for “main”!
  - settled on option 3 - either PR author or code manager hits "merge"
    - Michael W - person who clicks merge button has “author” field in commit?
      - Michael K - has seen in short-range weather app that author is person who opened PR (maybe a configurable setting?)
  - Default to “squash and merge” when merge commit
  - Michael K - add timeline; after a week maybe code manager merges, so author can control what goes in
    - Cheryl - someone who wants to add to a PR that has been approved should move it to draft
  - Michael W - should consider, in the future, that many code authors may not have access to pressing the merge button
