Constants / constants dictionary
- **????** (please add the name of the group working on the constants dictionary) have a constant dictionary and turn this into a Fortran module
- how about different sets? we only want one?
- we can write a piece of code to create a constant file and metadata file from the yaml constants dictionary that can be used by any host model
- need to agree on standard names
- current form is just a yaml file, little information on top
- we have metadata for the constants that get used in the physics
- changing the constants in an operational model is a difficult think, can add them as a separate set to the dictionary - the advantage being that people can test their models with different constants

NCAR/CPF progress
- Dave is in charge of making MPAS a CPF model and create a WRF suite in CPF
- has already identified most of the standard names in GFS physics that are needed by WRF physics
- working with Steve to generate a multi-model table of variables (standard names, ...), make this a webpage

Vertical direction and vertical coordinate
- we need to decide on the metadata standard to describe these