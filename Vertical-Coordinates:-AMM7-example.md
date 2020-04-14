### Examination of vertical coordinates within the AMM7 configuration




## Initial Thoughts (from Skype with [@anwiseNOCL](https://github.com/anwiseNOCL) on 13/03/20)

- Test setup script works and model runs from the ```./EXP00``` directory
- Output the initial conditions to check that the ```usrdef_istate.F90``` works as expected
- Set up the I/O in ```field_def_nemo-oce.xml``` to output appropriate fields at required frequencies (see ```field_def_nemo-oce.xml```)
- Add a 5th case to ```usrdef_istate.F90``` with analytical T/S profiles to check spline interpolation appropriate
- Explore the use of ```BDY``` (FRS and Flather) to prevent spurious circulation/reflections contaminating the signal
- Start to put together diagnostics for HPG tests (think about errors relative to mean flow etc, make use of MIN and MAX in the XML output control files)