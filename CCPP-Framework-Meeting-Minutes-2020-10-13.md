### Question about dependencies attribute:
If we have multiple dependencies options, they should be added:
```
dependencies = a.F90,b.F90
dependencies = d.F90,c.F90
```
would result in:
"a.F90,b.F90,d.F90,c.F90"

What should happen with:
```
dependencies = a.F90,b.F90
dependencies = none
```
Error? Ignore second line?

### Answer
`none` is not compatible with any other option (but blank is)

## Update on transition to cap_gen.py
- ...