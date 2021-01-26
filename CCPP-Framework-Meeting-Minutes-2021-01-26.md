## Agenda
- `capgen.py` progress
- Transition to `capgen.py`
- Other business

### `capgen.py` progress
- Working on PR addressing #346 (ignore missing optional arguments)
- Need to discuss requirements for host model to communicate threading information to CCPP suites
    - Suite needs `horizontal_loop_begin` and `horizontal_loop_end`
    - Chunked data turns into a flat array for suite-created data

### Transition to `capgen.py`
- Still working on the last IPD cleanup steps, and updating/simplifying the codebase
- Is it still realistic to target a transition to `capgen.py` by the end of February?

### Other business
- 