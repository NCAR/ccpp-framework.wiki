## Agenda

- `capgen.py` progress
- Transition to `capgen.py`
- Process for creating a master cross-lab standard name resource
- NCEP Central Operations WCOSS Implementation Standards
- Other business

## capgen.py process
- ...

## Transition to `capgen.py`
- ...

## Process for creating a master cross-lab standard name resource
- ...

## NCEP Central Operations WCOSS Implementation Standards
- https://www.nco.ncep.noaa.gov/idsb/implementation_standards/Implementation%20Standards%20v10.2.pdf?

## Other business
- Allocatable/pointer arrays as arguments to CCPP schemes (question from a user)
```
subroutine phys_scheme(..., array, ...)
    ...
    real, dimension(:,:), intent(inout), allocatable :: array
    ...
    if (allocated(array)) then
       ! use array
    end if
end subroutine
```