## Agenda

- [GitHub issues](#GitHub-issues)
  - [notes](#GitHub-notes)
- [Updates](#Updates-from-last-time)
- [Other business](#other-business)
  - [notes](#notes)

***
Attendees: Mike Kavulich, Dustin

## GitHub issues

 - [457: ccpp-framework not working with Python 3.11](https://github.com/NCAR/ccpp-framework/issues/457)
   - Fix in [PR 456](https://github.com/NCAR/ccpp-framework/pull/456); still not merged.
     - Will go in with [fv3atm PR 611](https://github.com/NOAA-EMC/fv3atm/pull/611)? Yes, no problems. Will be merged soon.


### GitHub notes

## Updates from last time

[Previous notes](https://github.com/NCAR/ccpp-framework/wiki/CCPP-Framework-Meeting-Minutes-2022-12-06)


## Other business

 - Mike Gave talk at AGU last week on CCPP Framework (https://agu.confex.com/agu/fm22/meetingapp.cgi/Paper/1184406)
   - Looks like videos are not posted yet, but those curious can see slides here: https://docs.google.com/presentation/d/1Yqaqo9QTJBlC2_1Rf6YTOJFmD1gA7roZ/edit#slide=id.p1

 - Other items?
   - ACOM group is bringing some aerosol using abstract data types (as compared to Fortran DDTs)
   - As we move forward, if abstract data types are used by aerosol community, it can become available in the CCPP Framework (it would be as usable as Fortran intrinsic types are today)
    - It would have methods as well
    - Github.com/NCAR/demo-radiation created by Steve G./Matt/ACOM which would be a good reference
    - Abstract data types would help interoperability for CCPP physics, esp. interstitials
    - But we need to be careful bcs abstract data types may end up being customized code for specific groups
    - Community would have to define the abstract data types that are needed for a community
    -  Francis is implementing an abstract data type specific for CAM so that MAM and KARMA can be used interchangeably in CAM



### Notes
