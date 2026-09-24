## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: Michael Kavulich, Cheryl Craig, Dom Heinzeller, Jordan Powers, RhaeSung Kim, Dustin Swales, Courtney Peverley, Jesse Nusbaumer

## GitHub [issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions)

### PRs

 - [[capgen-v1] Remove redundant suite name from suite cap symbols- #787](https://github.com/NCAR/ccpp-framework/pull/787)
   - Solves [Issue 786](https://github.com/NCAR/ccpp-framework/issues/786)

 - [Replace ccpp-prebuild and ccpp-capgen v0 with ccpp-capgen v1 #762](https://github.com/NCAR/ccpp-framework/pull/762) 🎉
   - Successfully brought in capgen_v1 into the UFS!

 - DOCUMENTATION: [Updates for capgen-v1](https://github.com/NCAR/ccpp-doc/pull/81)
   - Merged!


### Issues

 - [Inaccurate err msg when there is a trailing character of & at the end of the line #788](https://github.com/NCAR/ccpp-framework/issues/788)

 - [Update Wiki #763](https://github.com/NCAR/ccpp-framework/issues/763)
   - Mike updated all (?) pages in need of update, welcome review and comments:
     -  [main Wiki page](https://github.com/NCAR/ccpp-framework/wiki) ([diff](https://github.com/NCAR/ccpp-framework/wiki/Home/_compare/83298a46f32355c18fdb125ec8ee2ea3cf4df094...b81780a97d258a6704607bf36d1dfbf235eb9cf2))
     - [How to ask a question, report a bug, or ask for a new feature](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature) ([diff](https://github.com/NCAR/ccpp-framework/wiki/How-to-ask-a-question,-report-a-bug,-or-ask-for-a-new-feature/_compare/68477173edabaadfa947d991ed86259fdea17e08...754d5a1ee12c05df5302608c5d6e2b164ec949c9))
     - [Development workflow](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow) ([diff](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow/_compare/83da5e5f2d01c42d43290d549c84a5bc02f05ff5...488b7b7754e1c5cb2ab53273324f402e8adacb2a))
     - [Governance page](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Governance) ([diff](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Governance/_compare/88a470b32c967ac1c6bd3638a59eabc34397e08b...9490f2e0cb02e21b9e096d659ff52b5194477571))
       - Noted here that this is a draft, since I assume we will iterate

### Drafts/On Hold
 - [Suite variable tracker for Capgen.- #785](https://github.com/NCAR/ccpp-framework/pull/785)

## New items for discussion

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2026-09-10)

## Other business

## Meeting notes
- Remove redundant suite name from suite cap symbols (#787)
  - Needs review from Courtney, UFS folks
- Bug report from UFS when they introduced a new suite with very long name
  - Intel has 90 character combo name (hard limit)
  - Solution is to replace suite name with just “suite”
  - We should document the new limit with this fix (40 characters)
  - CCPP release at the very beginning of next fiscal year!!
- Suite variable tracker for capgen (#785)
  - Hold off on reviews - Dom made some good points, Dustin will rework as another entry point to ccpp
  - Dustin will move out of draft when it’s ready for review
  - Will be able to run standalone (assuming you have a datatable available)
- New issue - inaccurate err msg when there is a trailing character of & at the end of the line (#788)
  - Parser fails & spits out unhelpful error
  - Dom will make a fix
- Wiki
  - Mike noticed that the committee chair is supposed to rotate every two years
    - With parental leave, might be good to have someone take over (at least for next several months)
      - Leave likely will start 3rd week of october
      - Probably no CCPP work through the end of March when he’s back to full time
      - Grant leaving, Dustin taking over his responsibilities (so he won’t be volunteering to take over meeting)
      - Soren will take over some of Mike’s responsibilities (willing to act of de-facto meeting lead, if necessary)
    - Dom - we need to write governance such that NOAA folks must remain admins on repo