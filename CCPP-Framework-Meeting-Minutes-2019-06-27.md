CCPP usage at NCAR
- NCAR chemistry folks are furthest with using CCPP and implementing a model based on it
- Dave Gill tasked to manage transition of WRF physics to CCPP and make it work in MPAS

Strategy for hosting physics in different repositories: ccpp-physics, sima-physics, plus additional separate repositories for schemes under heavy development (e.g. MG microphysics)
- need to minimize duplication
- hierarchy of curation (schemes used in operation, development, ...)
- NOAA-NCAR discussion about using a single repository
- what are the governance rules for code review, which changes get accepted
    - NCAR has a governance process for SIMA
    - extending this to NOAA is more complicated 
    - NOAA is still working on this internally

How to progress with ccpp-framework development
- what else needs to be done by GMTB for CCPP at EMC
    - coupled model: build system, correct interstitial code, different metadat, ...
    - new parameterizations
- metadata, cap_gen, GFS data structures (how urgent?)
    - removing the GFS data structures requires functionality from cap_gen
    - it may be possible to change the memory layout on the host model side
