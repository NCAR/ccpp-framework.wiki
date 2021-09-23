## Agenda

### New business
- Debrief from GFDL Formal Seminar

### Old business
- Transition to capgen.py
- Dictionary of standard names
- CCPP proposal NOFO/JTTI

## Debrief from GFDL Formal Seminar
- There is a chance that GFDL will use the CCPP framework for their next (v5) model generation
- Important features / requirements:
    - handling of diagnostics - need to make sure that this fits in with the diagnostics features in capgen from NCAR/CGD
    - large number of land types used in LM4 - this fits in nicely with the suggested surface composite rework by NOAA/GSL
- Invite someone from GFDL to talk to us about their diagnostics package and what would be required from CCPP?
- GFDL is experimenting with the WRFv4 version of MYNN EDMF, this would be a good candidate for a shared physics parameterization
- A lot of interest / questions on governance and future development, including sunsetting old code
- What makes the CCPP attractive are the standardized interfaces and rules around clear documentation (incl. metadata = units, dimensions, ...) and features such as automatic unit conversions

## Transition to capgen.py
- GitHub project "capgen unification" https://github.com/NCAR/ccpp-framework/projects/3
- Additional people at NCAR looking at CCPP for converting physics used by CESM

## Dictionary of standard names
- Discussion of standard name for general heating rate https://github.com/ESCOMP/CCPPStandardNames/issues/22#issuecomment-916361252
- Basically settled, will open PR soon that will include a few additional standard names

## CCPP proposal NOFO/JTTI
- https://wpo.noaa.gov/Funding-Opportunities/FY22
- Submitted LOI 09/14/2021: see [here](https://docs.google.com/document/d/1N3T35oZIeXl6YVZx48OtNmytF28vNDCissjnJ7PykTo/edit)

