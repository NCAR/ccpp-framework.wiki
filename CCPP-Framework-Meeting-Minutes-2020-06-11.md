## Agenda
- multiple versions of physics schemes
- follow-up on active attribute, optional arguments
- discuss/explain the slide on suite definition files from Dave's talk at WRF/MPAS workshop

### Slide on suite definition files from Dave's talk at WRF/MPAS workshop
- this is issue https://github.com/NCAR/ccpp-framework/issues/275
- building blocks to construct suites from groups that are usually run together
- use include statement in the suite definition file that uses the group
- from Steve: scientists are excited about this idea
- has not been implemented yet (Dave's talk conveyed that differently), it will be several months before this gets implemented
- `cap_gen.py` will print out the suite as analyzed (i.e. synthesized), and also as part of the debug prints
