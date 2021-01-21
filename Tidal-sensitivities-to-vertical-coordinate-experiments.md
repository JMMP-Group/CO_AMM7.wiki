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


An earlier version of this page had a bug in the HPG code used and the analysis is thus incorrect. Here we review runs with a fresh run in NEMO 4.0.2 with correct HPG code.
([Old incorrect plots are still available here](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/old_tide_exp_incorrect_hpg_code/) )

Some important caveats are needed with respect to the short runs with only M2,S2,K1 and O1.
* The 4 constituent runs will have too large M2 in large tidal areas such as Bristol Channel, This is important as AMM7 runs typically over do the amplitude here. 
* It looks like the NOOS bathymetry used to derive the AMM7 domain is too smooth and lacks details on the celtic shelf that also reduce the amplitude on Bristol Channel. 
* The tidal data set used for AMM7 looks like it results in too low an amplitude at the Celtic shelf break. When we change to FES tides, the amplitude at the shelf break is closer to obs, but consequently the amplitude in Bristol is even larger again.


For these reasons above care needs to be take with regards to interpretation of Model V Obs for the short runs with only 4 constituents using the operational Bathy and Tidal forcing.

However, we can say for sure what impact the different coordinates have relative to the the base configuration of 51_LEV_SF12_RMAX_24 by directly inter-comparing the  fields  of amplitude  and phase.



## Impact of using short runs with only 4 constituents on analysis.
Before going further it is worth noting the impact of using only 4 tidal constituents in the analysis for the short runs.

To address that 2 long runs (2 years) with 15 constituents and just 4 have been run and we can inter-compare these to estimate
the impact of running with only 4 constituents has on the analysis of the tides.
Ideally we could revisit the sensitivity of the vertical experiments with long runs with all constituents.


![Here we compare directly the amplitude difference between the 4 constituent run and the 15 constituent run for M2](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/4_constit_v_15_constit/M2_HARM_DIFF_4_constituents_15_constituents.png)
![Here we compare directly the amplitude difference between the 4 constituent run and the 15 constituent run for S2](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/4_constit_v_15_constit/S2_HARM_DIFF_4_constituents_15_constituents.png)


We can also compare against obs, which shows that due to the reduced amplitude of M2, S2 in Bristol channel etc. the analysis with all 15 constituents agrees better.
E.G. ![see the high amplitude stats here are improves (less) in the analysis with all 15 constituents](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/4_constit_v_15_constit/PLOTS/STATS_FEW_V_ALL_AMM7_M2.svg)

Note some extra refinement with regard to nodal modulation over the period of the run is also needed for longer runs
