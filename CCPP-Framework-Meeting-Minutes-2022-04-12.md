## Agenda

- [capgen unification](#capgen-unification)
- [Other business](#other-business)

***

## capgen unification
- Vertical flipping of arrays?
    - Ongoing work with IAP model (old version of CESM)
    - All physics schemes are "upside down"
    - Can the framework help with this?
    - Needs the code to automatically flip it
    - Needs a way to encode this in the metadata: by scheme or by variable
    - A better solution is to rewrite schemes so that they don't care
        - This should be a recommendation because it is faster than copying arrays

## Other business
- Add initial version of ccpp_track_variables.py
    - https://github.com/NCAR/ccpp-framework/pull/419
- Coming to your inbox soon: ccpp_prebuild: ccpp stub and various bugfixes
    - https://github.com/NCAR/ccpp-framework/pull/436
- Three cleanup/bugfix PRs merged:
    - https://github.com/NCAR/ccpp-framework/pull/447
    - https://github.com/NCAR/ccpp-framework/pull/445
    - https://github.com/NCAR/ccpp-framework/pull/443