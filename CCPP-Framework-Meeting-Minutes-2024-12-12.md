## Agenda

- [GitHub issues/PRs](#GitHub-issuesPRs)
- [New items](#New-items-for-discussion)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
- [notes](#meeting-notes)

***
Attendees: 
Michael Kavulich, Dom Heinzeller, Michael Waxmonsky, Cheryl Craig, RhaeSung Kim, Courtney Peverley, Jesse Nusbaumer, Jordan Powers, Grant Firl, Soren Rasmussen

## GitHub issues/PRs

### CCPP Framework ([issues](https://github.com/NCAR/ccpp-framework/issues), [PRs](https://github.com/NCAR/ccpp-framework/pulls), [discussions](https://github.com/NCAR/ccpp-framework/discussions))

#### Drafts

 - [DRAFT TO DISCUSS: Add support and testing for equivalent units #571](https://github.com/NCAR/ccpp-framework/pull/571)

 - [Testing refactor](https://github.com/NCAR/ccpp-framework/pull/612)


### Standard names ([issues](https://github.com/ESCOMP/CCPPStandardNames/issues), [PRs](https://github.com/ESCOMP/CCPPStandardNames/pulls), [discussions](https://github.com/ESCOMP/CCPPStandardNames/discussions))

 - [Reconsideration of Add four wind CF variables #73? #77](https://github.com/ESCOMP/CCPPStandardNames/issues/77)

 - [What to do if there are two identical quantities from different schemes/processes that need to be kept apart? Issue#79](https://github.com/ESCOMP/CCPPStandardNames/issues/79)

 - [Update StandardNamesRules.rst: add _due_to_planetary_boundary_layer #80](https://github.com/ESCOMP/CCPPStandardNames/pull/80)
   - Update to `_due_to_PBL_processes`?
     - Dom points out this would be inconsistent with GWD

 - [Add/modify skin temperature at surface variables. #84](https://github.com/ESCOMP/CCPPStandardNames/pull/84)
   - Change `over_sea` to `over_ocean`, but then good to merge?

 - [add emissions names #86](https://github.com/ESCOMP/CCPPStandardNames/pull/86)
   - I have some suggested changes


## New items for discussion

- Tag up on last week's discussion
  - Clearly we need to update the [development workflow rules](https://github.com/NCAR/ccpp-framework/wiki/Development-Workflow)
    - https://docs.google.com/document/d/1iMh_iKsUrB_mOMF6lGkFggG85JV62NFkTjKJboqWvV8/edit?tab=t.0
  - Commits directly to main?

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2024-12-05)


## Other business

## Meeting notes
**Standard Names**
- Reconsideration of “add four wind CF variables #73” (#77)
  - Old issue - related PR is merged
  - Michael K to close
- What to do if there are two identical quantities from different schemes that need to be kept apart (#79)
  - Cheryl has been using “due_to” on CAM-SIMA side of things
  - Grant likes Matus’s suggestion
  - Cheryl - when do we use “from” vs “due to”
    - Grant - “due to” is process and “from” is a piece of code (but that’s just an instinct)
  - Dom - not at levels where high altitude levels - overlap with other variable
  - Jesse - are they triggering off of the same quantity?
    - Dom - guess is that they’re triggering off of different mechanisms
    - Grant - Maybe be more specific about the processes in the name instead of differentiating between pieces of code (will replace the vague “nonorographic”)
    - Grant - should update rules to explain differentiating between processes
- Update rules to add _due_to_planetary_boundary_layer (vs. PBL?) (#80)
  - Dom - Will need to document the abbreviations we use in the rules
  - Michael K - use abbreviation and then spell out full name in the long name
- Modify skin temperature at surface variables (#84)
  - Michael K to ping Steve Vahl to change “sea” to “ocean”
- Add emissions names (#86)
  - Michael K offered some names to comply with our rules
  - PR author needs to modify XML
  - Dom - “emissions” vs “emission”?
  - Michael W - will this be a naming rabbit hole? Residential? Traffic? Etc?
    - Michael K - as long as they’re meaningful distinctions, seems ok
    - Michael K - will ask if they will eventually a need a solo “residential” and a solo “commercial” emissions stdname
  - Jesse - put emissions in its own section?

**Discussion**
- Workflow discussion
  - People should take a look at Michael K’s document and offer suggestions on what we want to change
  - Will try the existing workflow of develop -> main and see if it “works” for everyone
- UCAR SEA conference in April
  - Dom - would be nice to have someone present on framework stuff
  - Abstracts due in January
- Michael K opening PR soon with standard name rules stuff we’ve been discussing!

