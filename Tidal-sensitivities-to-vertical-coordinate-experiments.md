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


## L51-sf12_0.24  Vs sz_L51_r10_s21

Here we compare the default coordinates as used in AMM7 operational model with the 51 sz r10 candidate.
![Spatial Comparison of M2 Amplitude and Phase L51 SF12 0.24 Vs SZ L51 R10 S21](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_V_SZ_PLOTS/2014_AMM7_M2.png)
 
Top left is the **_absolute error_** from Observations of **L51-SF12_0.24** _Amplitude_ - Absolute error of **sZ_L51_r10_s21**.
Thus blue infers the amplitude is worse than the reference vertical coordinates.

The top centre is the actual amplitude errors for L51-SF12_0.24 and the top right is the same for sZ_L51_r10_s21.
Its clear that the amplitude in the sZ_L51_r10_s21 run is too small in general compared to the observations. 

The bottom row of panels compares the phase. However, as the amplitude is clearly  much too week in the sZ_L51_r10_s21
there it is not worth dwelling on the phase at present.

The following scatter plot looks at the comparison of the two runs and plots the mean error of each as a line plot
again showing the clear low amplitude bias in the sZ_L51_r10_s21 case.
![Stats SF12 V SZ 51](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_V_SZ_PLOTS/FLAT_STATS_2014_AMM7_M2.png)


Looking at the difference in the model fields of amplitude, clearly the M2 and S2 amplitudes are  significantly reduced when changing from SF12 51 to sZ51 as may bee see in the following figure:
![Field Amplitude differences SF12 Vs sZ51](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_S2_O1_K1_AMP_SF12_M_SZ51.png)



## L51-sf12_0.24  Vs MEs_L51_r10-04

As in the above case we comapare the reference run of L51 SF12 RMAX 0.24 with the Multi Envelope approach in this case L51 R10 04


Below is the comparison of each against observations across in the AMM7 domain. 
![M2 Spatial SF12 V ME R10 04](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_V_ME_PLOTS/2014_AMM7_M2.png)

Here the comparison against observations is pretty similar. There is more red points in the upper left plot, indicating that the absolute error
int he Mes case is less than the reference SF12 run.


The stats are shown here:
![Statistics SF12 Vs MES](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_V_ME_PLOTS/FLAT_STATS_2014_AMM7_M2.png)
The RMSE error for both Amplitude and phase are slightly better than the reference configuration.


Comparing the amplitude fields and retaining the colour-scale used when comparing against sZ51 its clear there is no domain wide decrease or increase of amplitude:
![SF12 V MES Amplitude](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_S2_O1_K1_AMP_SF12_M_MEs_L51_r10-04.png)

We reduce the range of the colourscale bewlow to focus on differences between the reference configuration and the MES configuration.
There are some clear differences in Parts of the shelf such as the Irish Sea and English Channel but the deep sea remains largely the same.

![RESCALE SF12 V MES Amplitude](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/RESCALE_M2_S2_O1_K1_AMP_SF12_M_MEs_L51_r10-04.png)

## L51-sf12_0.24  Vs zp_L75_rXX

Here we compare the reference configuration against a pure z partial steps  configuration which is useful with reference to the sZ comparisons above.

The below is the spatial comparison against Observations for M2

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_V_SZ_75LEV_PLOTS/2014_AMM7_M2.png)

this is quite simlar to the pattern of difference with the sZ configuration.

Here are the stats for M2:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_V_SZ_75LEV_PLOTS/FLAT_STATS_2014_AMM7_M2.svg)

Which again shows a significant decrease in the mean M2 Amplitude.

Below is a comparison of the fields of amplitude diffed again against the reference SF12 configuration.
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_S2_O1_K1_AMP_SF12_M_zp_L75_rXX.png)
AS can bee seen there is a significant diminishment of the M2 amplitude, even more so than the sZ case highlighted first.

It is suspected that the thickness of the bottom levels in the Z like coordinates may be playing a role in the degradation of the M2 amplitude.


## Increase resolution for sZ case : sz_L51_r10_s21  Vs sz_L75_r10_s39


In this case we compare 2 sZ configurations with different grid resolution.

The Spatial Comparison for M2 against Observations is given as:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SZ_51_V_SZ_75_PLOTS/2014_AMM7_M2.png)

The amplitude in general is improved in the higher resolution case, though interealting the phase is a bit worse.

The statistics are can be compared:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SZ_51_V_SZ_75_PLOTS/FLAT_STATS_2014_AMM7_M2.svg)

and the intercomparison of the model fields of Amplitude are given here:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/RESCALE_M2_S2_O1_K1_AMP_sz_L51_r10_s21_M_sz_L75_r10_s39.png)

The amplitude of M2 is increased in the higher resolution run.

## Further sensitivities

Further sensitivies to model parameters for the sZ 51 configuration have been in investigated including
 * Changing CD : from, 0.005 to 0.001, with little effect:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SZ_CD_0.025_V_SZ_CD_0.001_PLOTS/2014_AMM7_M2.png)
 * Changing Free slip to partial Slip, which as expected  reduces the amplitude thus further degrading the M2 solution 
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SZ_FREE_SLIP_V_SZ_PARTIAL_SLIP_PLOTS/2014_AMM7_M2.png)
 * Changing the bottom friction from Log layer to Non linear, which degrades the M2 Amplitude:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SZ_LOG_V_SZ_NL_PLOTS/2014_AMM7_M2.png)
 * Changing Cd max to 0.05 (from 0.1)  : no effect, likely to only have an effect in large amplitude areas anyway if we further reduc
