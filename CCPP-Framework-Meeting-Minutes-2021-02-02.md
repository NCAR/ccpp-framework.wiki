## Agenda
- `capgen.py` progress
- Transition to `capgen.py`
- Other business

### `capgen.py` progress
- Working? on PR addressing #346 (ignore missing optional arguments)
- Concern about new rule for host model provision of 'block' information:
    - Host model most provide these block details when using blocked data structures, and/or `horizontal_loop_begin`/`horizontal_loop_end` when using flat data structures
        - Possible issue with the _and_, we could end up with two (different) definitions of `horizontal_loop_begin`/`horizontal_loop_end`.

### Transition to `capgen.py`
- Dom started working on the last IPD cleanup steps, and updating/simplifying the codebase

### Other business
