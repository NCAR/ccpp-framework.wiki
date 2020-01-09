Is a single `_init` routine enough to handle restart complexity?
- Do we need another phase to distinguish between coldstarts and warmstarts?
- Should physics manage restart information for the suite?

Transitioning to cap_gen.py with UFS - possible until end of June 2020? Stumbling blocks:
- handling of blocked data structure and accessing all blocks at once
- unit conversions
- build system; this should be easier now that we have an integrated cmake build
