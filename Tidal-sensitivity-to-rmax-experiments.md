# Sensitivity of tides to the rmax value on the shelf

## 1. AIM OF THE EXPERIMENTS

The aim of this set of experiments is to explore the sensitivity of tidal dynamics to the value of rmax used to define the envelope on the shelf. The results of this set of experiments are of interest for hybrid sz and MEs vertical discretization schemes. In order to save time, experiments are condcuted only for the sz vartical scheme. 

## 2. EXPERIMENTS SETUP

Experiment table is the following:  

| EXP NAME | Bathymetry rmax | Envelope rmax | Num. Levels |
| ---------|:---------------:| -------------:| -----------:|
| exp1     | NO SMOOTHING    | 0.10          | 21          |
| exp2     | 0.10            | 0.10          | 21          |
| exp3     | NO SMOOTHING    | 0.10          | 26          |
| exp4     | 0.10            | 0.10          | 26          |
| exp5     | NO SMOOTHING    | 0.24          | 21          |
| exp6     | 0.24            | 0.24          | 21          |
| exp7     | NO SMOOTHING    | 0.24          | 26          |
| exp8     | 0.24            | 0.24          | 26          |

## 3. RESULTS

### 3.1 M2 GENERAL ASSESSMENT STATISTICS
The following table presents the average Mean Error (ME) and Root Mean Square Error (RMSE) of M2 amplitude and phase values computed from tidal harmonic analysis of model SSH wrt the value computed from buoy measured SSH timeseries at particular locations in the NWS (see the plots in the next sections for a scatter plot of the different bouy locations and ME and RMSE values). 

| EXP NAME         | AMP ME (cm) | AMP RMSE (cm) | PHASE ME (deg) | PHASE RMSE (deg) |
| -----------------|:-----------:| -------------:| --------------:| ----------------:|
| sf12-0.24 (CTRL) | 3.242       | 11.380        | 2.775          | 13.934           |
| exp1             | 4.573       | 13.118        | 4.189          | 14.983           |
| exp2             | 5.589       | 11.179        | -2.287         | 13.025           |
| exp3             | 4.555       | 13.045        | 4.354          | 14.896           |
| exp4             | 5.659       | 11.278        | -2.260         | 12.978           |
| exp5             | 3.530       | 10.693        | 2.723          | 13.400           |
| exp6             | 4.050       | 9.866         | -0.163         | 13.363           |
| exp7             | 3.590       | 10.636        | 2.717          | 13.427           |
| exp8             | 4.203       | 9.914         | -0.315         | 13.364           |

### 3.2 M2 ASSESSMENT PLOTS

#### 3.2.1 EXP 1

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp1_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp1_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 2

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp2_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp2_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 3

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp3_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp3_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 4

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp4_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp4_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 5

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp5_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp5_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 6

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp6_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp6_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 7

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp7_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp7_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### 3.2.1 EXP 8

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp8_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp8_STATS_2014_AMM7_M2.png" width="1000" height="500" />