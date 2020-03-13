### Examination of vertical coordinates within the AMM7 configuration

_Interested parties: Diego Bruciaferri, Nico Bruneau, James Harle, Helene Hewitt, Jason Holt, Maria Luvena, Pierre Mathiot, Enda O’Dea, Jeff Polton, Sarah Wakelin_

As part of the JMMP 2019/20 workplan we are planning to test shelf developments in CO8-AMM15 and develop a ‘shelf-enabled’ global model capability (Objective S1.6a,b). This work is being done under the guises of the CLASS project . One of the considerations is concerned with the choice of vertical coordinates to employ in such configurations. An evaluation of the various vertical coordinates developed within both the NOC and the UK Met Office will be evaluated using the AMM7 configuration. The outcomes of which, will provide guidance for Objectives S1.6a and b, and S2.3 (helping to reduce NW shelf errors in CO8-AMM15).


## Initial Thoughts (from Skype with [@anwiseNOCL](https://github.com/anwiseNOCL) on 13/03/20)

- Test setup script works and model runs from the ```./EXP00``` directory
- Output the initial conditions to check that the ```usrdef_istate.F90``` works as expected
- Set up the I/O in ```field_def_nemo-oce.xml``` to output appropriate fields at required frequencies (see ```field_def_nemo-oce.xml```)
- Add a 5th case to ```usrdef_istate.F90``` with analytical T/S profiles to check spline interpolation appropriate
- Explore the use of ```BDY``` (FRS and Flather) to prevent spurious circulation/reflections contaminating the signal
- Start to put together diagnostics for HPG tests (think about errors relative to mean flow etc, make use of MIN and MAX in the XML output control files)