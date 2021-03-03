# Sensitivity of tides to the rmax value on the shelf

## 1. AIM OF THE EXPERIMENTS

The aim of this set of experiments is to explore the sensitivity of tidal dynamics to the value of rmax used to define the envelope on the shelf. The results of this set of experiments are of interest for hybrid sz and MEs vertical discretization schemes. In order to save time, experiments are condcuted only for the sz vartical scheme. 

## 2. EXPERIMENTS SETUP

Experiment table is the following:  

| EXP NAME | Bathymetry rmax | Envelope rmax | Num. Levels | Max Depth s-lev (m) (*)|
| ---------|:---------------:| -------------:| -----------:| ----------------------:|
| exp1     | NO SMOOTHING    | 0.10          | 21          | 225                    |
| exp2     | 0.10            | 0.10          | 21          | 225                    |
| exp3     | NO SMOOTHING    | 0.10          | 26          | 491                    | 
| exp4     | 0.10            | 0.10          | 26          | 491                    |
| exp5     | NO SMOOTHING    | 0.24          | 21          | 225                    |
| exp6     | 0.24            | 0.24          | 21          | 225                    |
| exp7     | NO SMOOTHING    | 0.24          | 26          | 491                    |
| exp8     | 0.24            | 0.24          | 26          | 491                    |

(*) This is the depth of the 22nd (27th) W-level for the configuration with 21 (26) s-levels.

## 3. RESULTS

### 3.1 M2 GENERAL ASSESSMENT STATISTICS
The following table presents the average Mean Error (ME) and Root Mean Square Error (RMSE) of M2 amplitude and phase values computed from tidal harmonic analysis of model SSH wrt the value computed from buoy measured SSH timeseries at particular locations in the NWS (see the plots in the next sections for a scatter plot of the different bouy locations and ME and RMSE values). 

| EXP NAME         | AMP ME (cm) | AMP RMSE (cm) | PHASE ME (deg) | PHASE RMSE (deg) |
| -----------------|:-----------:| -------------:| --------------:| ----------------:|
| sf12-0.24 (CTRL) | 3.2         | 11.4          | 2.8            | 13.9             |
| exp1             | 4.6         | 13.1          | 4.2            | 15.0             |
| exp2             | 5.6         | 11.2          | -2.3           | 13.0             |
| exp3             | 4.6         | 13.1          | 4.4            | 14.9             |
| exp4             | 5.7         | 11.3          | -2.3           | 13.0             |
| exp5             | 3.5         | 10.7          | 2.7            | 13.4             |
| exp6             | 4.1         | 9.9           | -0.2           | 13.4             |
| exp7             | 3.6         | 10.6          | 2.7            | 13.4             |
| exp8             | 4.2         | 9.9           | -0.3           | 13.4             |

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

## 4. sz vs MEs

### 4.1 EXPERIMENTS SETUP

| EXP NAME         | Bathymetry rmax | Envelope rmax | Num. Levels | Max Depth |
| -----------------|:---------------:| -------------:| -----------:| ---------:|
| sz_r24_26        | NO SMOOTHING    | 0.24          | 26          | 491       |
| MEs_r24-07-04    | NO SMOOTHING    | 0.24          | 24          | 250       |

### 4.2 RESULTS

| EXP NAME         | AMP ME (cm) | AMP RMSE (cm) | PHASE ME (deg) | PHASE RMSE (deg) |
| -----------------|:-----------:| -------------:| --------------:| ----------------:|
| sf12-0.24 (CTRL) | 3.2         | 11.4          | 2.8            | 13.9             |
| sz_r24_26        | 3.6         | 10.6          | 2.7            | 13.4             |
| MEs_r24-07-04    | 3.8         | 11.2          | 2.6            | 13.8             |

#### sz_r24_26        

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp7_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/exp7_STATS_2014_AMM7_M2.png" width="1000" height="500" />

#### MEs_r24-07-04       

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/MEs_L51-r24-07_opt_v2_2014_AMM7_M2.png" width="1000" height="500" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/tides_rmax/MEs_L51-r24-07_opt_v2_STATS_2014_AMM7_M2.png" width="1000" height="500" />