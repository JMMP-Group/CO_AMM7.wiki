This wiki page is to collect thoughts and ideas in one place. If these become bona fide tasks then raise a ticket under [issues](https://github.com/JMMP-Group/AMM7_zgr/issues) so they can be tracked.

Initial Thoughts: Skype with [@jdha](https://github.com/jdha) and [@anwiseNOCL](https://github.com/anwiseNOCL) on 13-03-20

- Test setup script works and model runs from the ```./EXP00``` directory ([#1](https://github.com/JMMP-Group/AMM7_zgr/issues/1))
- Output the initial conditions to check that the ```usrdef_istate.F90``` works as expected
- Set up the I/O in ```field_def_nemo-oce.xml``` to output appropriate fields at required frequencies (see ```field_def_nemo-oce.xml```)
- Add a 5th case to ```usrdef_istate.F90``` with analytical T/S profiles to check spline interpolation appropriate ([#8](https://github.com/JMMP-Group/AMM7_zgr/issues/8))
- Explore the use of BDY (FRS and Flather) to prevent spurious circulation/reflections contaminating the signal ([#9](https://github.com/JMMP-Group/AMM7_zgr/issues/9))
- Start to put together diagnostics for HPG tests (think about errors relative to mean flow etc, make use of MIN and MAX in the XML output control files)
