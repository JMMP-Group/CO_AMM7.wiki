# Assessment of primary tidal constituents against obs in AMM7 with reference to SF12 51 Level RMAX=0.24 as the current benchmark


[Click Here for the full set of plots for all constituents and vertical coordinates](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/)


Here we run a quick set of experiments with a subset of the candidate vertical coordinates in AMM7


All runs are for a constant density ocean, forced only by tides.

Tidal constituents are

M2, S2, K1, O1

The runs start on December 10th and run up to the end of the following March. The tidal analysis does not start until January to eliminate any
spin up issues.

A separate experiment has shown that an experiment started in March from rest quickly converges upon the fully spun up system in a matter of 3 days,
so the 21 days used as spin up is certainly more than enough.
![Convergence of barotropic tides from cold started run to fully spun up run](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/Compare_Spin_up_Tides_M2_S2_K1_O1_AMM7.svg)


An earlier version of this page had a bug in the HPG code used and the analysis is thus incorrect. Here we review rusn with a fresh run in NEMO 4.0.2 with correct HPG code.
([Old incorrect plots are still available here](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/old_tide_exp_incorrect_hpg_code/)







