# Assessment of primary tidal constituents against obs in AMM7 with reference to SF12 51 Level RMAX=0.24 as the current benchmark
# Table of Contents
1. [Overview of model runs and caveats about shorter runs and AMM7 forcings and bathy](#Overview)
    1. [Impact of using short runs with only 4 constituents on analysis.](#Impact_Short)
    1. [Tidal forcing data set (FES versus Operational Tides)](#FES)
    1. [Reference Density](#Density) 
    1. [Bathymetry](#Bathy)
1. [Actual Vertical Coordinate Sensitivities](#Actual)
    1. ME
          1. [Multi Envelope L51  R10 04](#ME_L51_R10_04)
          1. [Multi Envelope L51  R10 07](#ME_L51_R10_07)
    1. SZ
          1. [SZ_L51_R10_S21](#SZ_L51_R10_S21)
    1. ZP
          1. [ZP_L101_RXX](#ZP_L101_RXX)
1. [2 Year year Runs 15 Constituents](#2year)
    1. [SF12 R24 V R10 2 Year 15 Constituents](#L51_SF12_24_V_L51_SF12_10_15)
    1. [MEs-L51_rmax-0.07 15 constituents](#MEs-L51_rmax-0.07_15)
    1. [SZ_L51_r10_s21 15 constituents](#sz_L51_r10_s21_15)


[Click Here for the full set of plots for all constituents and vertical coordinates](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/)

<a name="Overview"></a>
#  Overview of model runs and caveats about shorter runs and AMM7 forcings and bathy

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
* The 4 constituent runs will have too large M2 in large tidal areas such as Bristol Channel. This is important as AMM7 runs typically over do the amplitude here. 
* It looks like the NOOS bathymetry used to derive the AMM7 domain is too smooth and lacks details on the Celtic Shelf that also reduce the amplitude on Bristol Channel. 
* The tidal data set used for AMM7 looks like it results in too low an amplitude at the Celtic shelf break. When we change to FES tides, the amplitude at the shelf break is closer to obs, but consequently the amplitude in Bristol is even larger again.


For these reasons above care needs to be take with regards to interpretation of Model V Obs for the short runs with only 4 constituents using the operational Bathy and Tidal forcing.

However, we can say for sure what impact the different coordinates have relative to the the base configuration of 51_LEV_SF12_RMAX_24 by directly inter-comparing the  fields  of amplitude  and phase.


<a name="Impact_Short"></a>
## Impact of using short runs with only 4 constituents on analysis
Before going further it is worth noting the impact of using only 4 tidal constituents in the analysis for the short runs.

To address that 2 long runs (2 years) with 15 constituents and just 4 have been run and we can inter-compare these to estimate
the impact of running with only 4 constituents has on the analysis of the tides.
Ideally we could revisit the sensitivity of the vertical experiments with long runs with all constituents.

Here we compare directly the amplitude difference between the 4 constituent run and the 15 constituent run for M2
![Here we compare directly the amplitude difference between the 4 constituent run and the 15 constituent run for M2](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/4_constit_v_15_constit/M2_HARM_DIFF_4_constituents_15_constituents.png)
Here we compare directly the amplitude difference between the 4 constituent run and the 15 constituent run for S2
![Here we compare directly the amplitude difference between the 4 constituent run and the 15 constituent run for S2](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/4_constit_v_15_constit/S2_HARM_DIFF_4_constituents_15_constituents.png)


We can also compare against obs, which shows that due to the reduced amplitude of M2, S2 in Bristol channel etc. the analysis with all 15 constituents agrees better.
E.G. see the high amplitude stats here are improved (less) in the analysis with all 15 constituents.
see the high amplitude stats here are improved (less) in the analysis with all 15 constituents ![see the high amplitude stats here are improves (less) in the analysis with all 15 constituents](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/4_constit_v_15_constit/PLOTS/STATS_FEW_V_ALL_AMM7_M2.svg)

Note some extra refinement with regard to nodal modulation over the period of the run is also needed for longer runs
(this is taken account of in the analysis scripts)
<a name="FES"></a>
### Tidal forcing data set (FES versus Operational Tides)

It looks like in the default run that the tides are weak at the shelf break.
I did a quick interpolation of FES2014 tides to the AMM7 grid. It looks like something might be wrong with it or  the op tide at the northern bdy, worth investigating further but beyond scope here (FES is 2D domain wide , whereas oper is specific to each bdy segment)
however, ignoring  that it's clear that the M2 amplitude in Biscay, emanating from the southern  boundary is larger in FES2014.
M2 Amplitude FES V Oper
 ![M2 Amplitude FES V Oper](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/FESTIDES_V_OPTIDES/M2_HARM_DIFF_FES_TIDES_OPER_TIDES.png)

when we compare like for like run with just the tidal forcing changed we can see that at the shelf break compared to observations the FES2014 run is better. This increases the amplitude on shelf so areas that are already too large are even more so despite, better amplitude at the shelf break. I am inclined to think that the AMM7 model is thus doing well only because of the tides being too weak and so we may be highlighting further AMM7 issues. Note in AMM15 there is not such bias at the shelf break and the tides in Bristol channel are comparatively good.


![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/FESTIDES_V_OPTIDES/CO6.2_1026_Fla_tides_V_CO6.2_1026_FES2014_Tides_PLOTS/2014_AMM7_M2.png)
In the above a run wit FES2014 tides and with the operational tides are compared to observations. As the amplitude is larger at the shelf break in FES2014, it agrees better with observations here. However, on shelf it is generally worse, except the Irish Sea, as AMM7 is generally overestimating M2 so a further increase in Amplitude degrades things further. 
<a name="Density"></a>
### Ref Density

The default ref density used in 4.0.2 is 1026 . however, in CO6 NEMO3.6, it is changed to 1020.
The runs done with the vertical coordinate are all done with the default of 1026.

When we compare 2 runs of V 3.6 with 1020 and 1026 it's clear the reference density change improves the solution in AMM7.
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/REF_DENSITY/SF12_36_1026_V_SF12_36_1020_PLOTS/2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/REF_DENSITY/SF12_36_1026_V_SF12_36_1020_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/REF_DENSITY//M2_HARM_DIFF_REF1010_REF1026.png)
<a name="Bathy"></a>
### Bathymetry

This was prompted by the better performance of AMM15 with TPXO tides. It doesn't underestimate the tides at the shelf break as in AMM7 and yet still does a pretty good job n Bristol Channel etc.

It's underlying bathy is that of EMODNET. I did a very quick rough and ready interpolation of that to AMM7 grid.
I didn't spend time fixing issue with LSM or pre-smoothed  etc. which would likely be required to get a reasonable EMODNET version of AMM7
but while time might not be finite, my time is finite. Clearly The Baltic has a problem in EMODNET case as a result.

It's pretty clear that the ruggedness of the AMM7 bathy in the Celtic sea is very low compared to AMM15 and EMODNET.
Some of that will be down to resolution loss, but it appears that some must be down to either too much pre-smoothing
or detail lacking in its source input,  the NOOS bathy.

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/NOOS_V_EMODNET/M2_HARM_DIFF_NOOS_EMODNET.png
)
Here the comparison with original tides that tend to underdo the tides at the shelf break
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/NOOS_V_EMODNET/CO6.2_1026_NOOS_V_CO6.2_1026_EMOD_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/NOOS_V_EMODNET/CO6.2_1026_NOOS_V_CO6.2_1026_EMOD_PLOTS/2014_AMM7_M2.png)
Here it actually under does the tides,

we can also compare a run with FES tides

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/NOOS_V_EMODNET/CO6.2_1026_FES_EMOD_V_CO6.2_1026_FES_NOOS_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/NOOS_V_EMODNET/CO6.2_1026_FES_EMOD_V_CO6.2_1026_FES_NOOS_PLOTS/2014_AMM7_M2.png)


<a name="Actual"></a>
# Actual Vertical Coordinate Sensitivities

## Multi Envelope
<a name="ME_L51_R10_04"></a>
### Multi Envelope L51  R10 04

This ME approach uses rmax of 04 so more likely to have a stronger effect.

The M2 tide compared to the base run is generally worse. Where amplitudes were too large previously there are larger again for this ME configuration. Not just Bristol, St. Malo but also Aberdeen, The Wash.

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-04_PLOTS/2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-04_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-04_PLOTS/2014_AMM7_S2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-04_PLOTS/STATS_2014_AMM7_S2.png)
<a name="ME_L51_R10_07></a>
### Multi Envelope L51 R10 07 
Slightly less z like steps but statistically pretty similar to 04 case.

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-07_PLOTS/2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-07_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-07_PLOTS/2014_AMM7_S2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-07_PLOTS/STATS_2014_AMM7_S2.png)

The Direct field comparison for M2 Amplitude Versus L51 SF12 RMAX 24 is:

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_MEs_L51_r10-07_PLOTS/M2_HARM_DIFF_L51_ME_07_L51_SF12_024.png)

This highlights the increased Amplitude in Bristol channel and Celtic Sea

## SZ
<a name="SZ_L51_R10_S21"></a>
### SZ L51 R10 S21
This is a closer match to the reference SF12 RMX 24  configuration than the ME case but it also has larger tides in Bristol etc.

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_sz_L51_r10_s21_PLOTS/2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_sz_L51_r10_s21_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_sz_L51_r10_s21_PLOTS/2014_AMM7_S2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_sz_L51_r10_s21_PLOTS/STATS_2014_AMM7_S2.png)

The Direct field comparison for M2 Amplitude Versus L51 SF12 RMAX 24 is:

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_sz_L51_r10_s21_PLOTS/M2_HARM_DIFF_SZ_L51_R10_S21_L51_SF12_024.png)

Note at the shelf break there are some interesting differences at the small scale.
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/base_402_V_sz_L51_r10_s21_PLOTS/M2_HARM_DIFF_SHELF_BREAK_L51_SF12_024_sz_L51_r10_s21.png)

## Z partial Step
<a name="ZP_L101_RXX"></a>
### ZP_L101_RXX

Here we compare a 100 level ZP run. It is pretty much universally worse than the reference run.

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_51_R24_V_zp_L101_rXX_PLOTS/2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_51_R24_V_zp_L101_rXX_PLOTS/STATS_2014_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_51_R24_V_zp_L101_rXX_PLOTS/2014_AMM7_S2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/SF12_51_R24_V_zp_L101_rXX_PLOTS/STATS_2014_AMM7_S2.png)

Looking at the field difference, it results in much much larger amplitude Celtic shelf into the Bristol channel,
and smaller tides in the Irish Sea. Clearly we wan to avoid z like stepping if possible on the shelf.

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_HARM_DIFF_zp_L101_rXX_L51_SF12_024.png)


 
<a name="2year"></a>
# 2 Year Year Runs with  15 Constituents

Because the experiments are now closer together with the last summer's bug removed and the demonstrated overestimation of M2 when using only 4 constituents, we re-run with 15 constituents as in oper AMM15 for 2 years. Mean Nodal corrections are applied over the 2 years.
Note reference density remains 1026 (not 1020 as in 3.6 operation AMM7), use old tidal forcing and op bathy.
<a name="L51_SF12_24_V_L51_SF12_10_15"></a>
## SF12 R24 V R10 15 constituents
Before revisiting the ME and SZ configurations, we compare the case with SF12 and RMAX=10 (more similar to what AMM15 has)

We do this as in effect this will be more like the candidate ME and SZ  configurations in terms of imposed steps and are interested if it has similar biases.

Here we show M2 RMAX 24 V RMAX 10
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/L51_SF12_24_V_L51_SF12_10_PLOTS/2013_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/L51_SF12_24_V_L51_SF12_10_PLOTS/STATS_2013_AMM7_M2.png)

Here the stats show that the RMAX 10 case in M2 amplitude has an RMSE of **13.269 cm** compared to **11.035 cm** of RMAX 24.
The amplitude  is almost universally worse in spatial plots in Rmax=10 case both for amplitude and phase. 
Weaker in the Irish Sea where Rmax=24 was already weaker, larger in Bristol Channel where it as already larger.
The direct field differences are here:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_HARM_DIFF_L51_SF12_24_L51_SF12_10.png)
It is interesting that the change in the Bristol channel is not as large as seen in earlier experiments of ME  or SZ but 
the difference  in the Irish sea and North Sea coast is larger. It looks like changing from RMAX 24 to 10 has a more broad area of effect.
So although areas where it over amplifies might bess less then ME or SZ it acquires more difference from obs in other parts of the domain

## ME 15 Constituents
<a name="MEs-L51_rmax-0.07_15"></a>
### MEs-L51_rmax-0.07 15 constituents
WE revisit the ME L51 RMAX 0.07 case but with the 15 constituents

Here we compare it to the the reference of SF12 Rmax 0.24 

![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/L51_SF12_24_V_MEs-L51_rmax-0.07_v2_PLOTS/2013_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/L51_SF12_24_V_MEs-L51_rmax-0.07_v2_PLOTS/STATS_2013_AMM7_M2.png)

The RMSE is is similar to SF12 with an rmax of 10, **13.439 cm** versus **13.269 cm**, but where it is different to SF12 RMAX 24 is a bit different. The North Sea coast is actually pretty similar to SF12 RMAX 24 which is not the case for SF12 RMAX 10.
Indeed the Mean errors for M2 Amplitude are 

|  Type | SF12 RMAX 24 | SF12 RMAX 10| ME RMAX 07 |
|------|----------- | ----------- | ---------|
| Mean Error | 2.53 cm   |    2.28  cm | 4.07 cm |
so that the ME case tends  have larger errors where the model is already large, whereas the SF12 RMAX 10 case is both underestimating and overestimating by more then SF12 RMAX 24 so ends up with a similar mean error.

The Mean difference in the M2 Amplitude field is:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_HARM_DIFF_L51_SF12_24_MEs-L51_rmax-0.07.png)
As expected much less difference in North Sea, Irish Sea, etc but larger difference in the Bristol Channel.


## SZ 15 Constituents
<a name="sz_L51_r10_s21_15"></a>
### sz_L51_r10_s21 15 constituents


Here we revisit the SZ r10 S21 case with 15 constituents.


The M2 mp and phase care compared to the reference SF12 RMAX 24 case here:
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/L51_SF12_24_V_sz_L51_r10_s21_PLOTS/2013_AMM7_M2.png)
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/L51_SF12_24_V_sz_L51_r10_s21_PLOTS/STATS_2013_AMM7_M2.png)

This fills out the error table for amplitude:
|  Type | SF12 RMAX 24 | SF12 RMAX 10| ME RMAX 07 | SZ R10 S21 |
|------|----------- | ----------- | ---------| ---- |
| Mean Error | 2.53 cm   |    2.28  cm | 4.07 cm | 3.84 cm |
| RMSE | 11.035 cm | 13.269 cm | 13.439 cm | 12.689 cm| 

So of the long runs for M2 amplitude it is the closes to the reference though still roughly RMSE 2 cm worse.

It has similar patterns of difference to SF12 RMAX 24 as the ME case with it tending to over do the amplitude in Bristol Channel etc.

The Direct field difference with SF12 Rmax 24 is : 
![](http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tide_exps/M2_HARM_DIFF_L51_SF12_24_SZ_L51_R10_S21.png)

Which as expected has similar difference fields but by less degree to the ME comparison with SF12 RMAX 24.
