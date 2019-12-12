Agenda:
- discussion/update on outputting diagnostic variables from physics
- discussion on how to handle redundancy between suite definition file and model namelist

Suite definition files and model namelists:
- choosing physics schemes is responsibility of the suite definition file, but changing the number of tracers (e.g. turning graupel on or off) is a runtime configuration that affects both the host model and the physics
- namelists specific to schemes only will be difficult (some values may affect multiple schemes)


Misc:
- different suites for parent and nest? need to check where we are with this at the moment
- move towards using the project board for ccpp-framework

