# Assessment of AMM7 HPGE sensitivity to NEMO code, initial condition and lateral viscosity settings

## 1. INTRODUCTION

### 1.1 Aim 
The aim of this set of experiments is to explore the sensitivity of HPGE in the AMM7 domain to 
1. NEMO code, i.e. AMM7-CO5 (using NEMO3.4) and AMM7-CO6.2 (using NEMO3.6)
2. The initial condition
3. The setting of the Laplacian and bi-laplacian lateral viscosity
 
We compare HPG errors of AMM7 configurations using Siddorn&Furner2012 s-levels (sf12) or z-partial steps (zps), i.e. differing only in the vertical coordinate system.

### 1.2 HPGE experiments
a) **SF12 experiments**: in this set of experiments we try to reproduce the Siddorn & Furner 2012 HPGE test. We compare two AMM7-CO6.2 models using sf12 or zps vertical discretization schemes and one AMM7-CO5 model using sf12. 

b) **IC experiments**: in this set of experiments we test the sensitivity of HPGE to the initial stratification. We compare the errors of runs using the SF12 analytic T&S initial condition with the ones of runs initialised with the JMMP T&S initial profiles. AMM7-CO6.2 models using both sf12 and zps vertical coordinates are tested and compared.

c) **DYNsf12 experiments**: in this set of experiments we test the sensitivity of HPG errors in AMM7-CO6.2 to different setups of the lateral viscosity with sf12 levels. 

## 2. SF12 EXPERIMENTS

### 2.1 Aim 
To reproduce the Siddorn & Furner 2012 HPGE test (section 3.4 of their paper).

### 2.2 Experiments table

| EXP NAME  | INIT. COND. | VERT. COORD. | SHELF CONFIG. | NEMO CODE |
|-----------|-------------|--------------|---------------|-----------|
| SF12_sf12_CO6.2 | Siddorn&Furner 2012 | sf12 | CO6.2   | 3.6       |
|                 | eq. pag 10 (SF12)   |   |  |         |           |
| SF12_zps_CO6.2  | Siddorn&Furner 2012 | zps  | CO6.2   |  3.6      |
|                 | eq. pag 10 (SF12)   |      |         |           |
| SF12_sf12_CO5   | Siddorn&Furner 2012 | sf12 | CO5     |  3.4      |
|                 | eq. pag 10 (SF12)   |      |         |           |

### 2.3 NEMO setting

+ 10 days long run 
+ Hourly 3D output – analysis ignoring the part of the domain south of 44deg N 
+ Constant Laplacian viscosity = 30 m2/s  - along geopotential surfaces 
+ Constant lateral bi-laplacian viscosity = -1.e10 m4/s - along model levels 
+ Constant lateral Laplacian diffusivity = 0.1e-6 m2/s - along geopotential levels 
+ Constant vertical viscosity and diffusivity = 0.1e-6 m2/s 
+ Baroclinic timestep = 300 s  
+ Barotropic timestep = 10 s 
+ Open lateral boundaries keeping constant the values of the initial condition 
+ Initial condition:  
  - T from analytical eq. at pag 10 of the paper (see figure below) 
  - S = 35.5 
  - u, v, ssh = 0 
+ TVD advection scheme for tracers 
+ Energy and enstrophy conserving scheme for momentum advection 
+ Free slip lateral boundary conditions 
+ Jacobian pressure scheme to compute horizontal pressure gradients 
+ Log-layer bottom friction with minimum drag coefficient = 0.001 

Differences with the setting of paper: 
+ In this test model s-levels follow an envelope with rmax=0.24 while in the paper model levels follow the topography --> we should expect lower spurious currents in this experiment 
+ Negligible vertical diffusivity and viscosity (rn_avt0 = 0.1e-6, rn_avm0 = 0.1e-6) while in the paper they use nihil vertical diffusivity and viscosity. We don't expect any difference.  
+ Negligible horizontal diffusivity (rn_aht_0 = 0.1e-6)  while in the paper they use nihil horizontal diffusivity. We don't expect any difference.  
+ In the paper they use a baroclinic timestep of 150 s and a barotropic timestep of 5 s. A test has been done with this setting and there are no differences with the main run using 300 s and 10 s.  
+ In the paper they use a minimum drag coefficient of 0.0025. A test has been conducted using this value for the minimum drag coefficient and there  are no major differences with the main run using 0.001. 

### 2.4 Results

**2.4.1 SF12_sf12_CO6.2** 

In Siddorn&Furner 2012 mean and maximum currents after 180 hours are of the order of 2x10-5 and 2x10-3 m/s respectively (see Fig. 8 of the paper).
In our experiment, maximum currents after 180 hours are of the order of 2 m/s (Fig. 1) and 1x10-3  (Fig.2) respectively. A zoom in the first 50 hours of the timeseries reveals that also in our experiments maximum and mean currents are characterised by oscillations as in Siddorn&Furner 2012 (or other studies, e.g. Bruciaferri et al. 2018). However, after ~20 hours in our experiments the model seems to develop some important dynamics which drives the maximum currents to grow up to 1-2 m/s.

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_sf_CO5_Umax.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_sf_CO5_Umax_2days.png" width="400" height="200" />

Fig.1 Hourly timeseries of maximum currents of the domain after 180 h (left) and 50 h (right) of AMM7-CO6.2 with sf12 model levels. Analysis does not consider the part of the domain southern 44 degN 

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_sf_CO5_Umean.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_sf_CO5_Umean_2days.png" width="400" height="200" />

Fig.2 Hourly timeseries of mean currents of the domain after 180 h (left) and 50 h (right) of AMM7-CO6.2 with sf12 model levels. Analysis does not consider the part of the domain southern 44 degN

Siddorn & Furner 2012 shows a map of depth averaged spurious currents after 1h (fig. 9 left of their paper) which agrees in values with the one produced after 1h of our run (Fig. 3a). On the other hand, their plot of column maximum current speeds (fig. 10 left of their paper) shows currents of the order of 10-4 m/s while in our experiments (see Fig. 3b) we have column maximum currents of the order of 10-2 m/s in the Bay of Biscay. 

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_sf_CO5_Ubt_1h.png" width="400" height="400" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_sf_CO5_map_Umax_48hr.png" width="400" height="400" />

Fig.3 Maps of depth averaged current speeds after 1 h (left) and column maximum current speeds after 48 h (right) of AMM7-CO6.2 using sf12 levels. Analysis does not consider the part of the domain southern 44 degN

**2.4.2 SF12_zps_CO6.2**

When using zps levels, maximum spurious currents after 180 hours are of the order of 10-3 m/s and mean currents are of the order of 10-6 m/s, in agreement with previous studies.

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_zp_CO5_Umax.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO6.2_SF12_zp_CO5_Umean.png" width="400" height="200" />

Fig.4 Hourly timeseries of maximum (top) and mean (bottom) spurious current speeds after 180 h of AMM7-CO6.2 with zps levels.

**2.4.3 SF12_sf12_CO5**

In the case of AMM7-CO5 using NEMO3.4 and sf12 vertical levels, maximum spurious currents after 180 hours are around of 1-2 m/s (see Fig 5).

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/CO5.0_SF12_sf_CO5_Umax.png" width="600" height="400" />

Fig.5 Timeseries of maximum spurious current speeds after 180 h with the AMM7-CO5 model.

### 2.5 Conclusion

+ We are not able to reproduce the results of Siddorn & Furner 2012;
+ HPGE obtained with different versions of NEMO code are consistent.

## 3. IC EXPERIMENTS

### 3.1 Aim 
To assess the impact of the initial condition chosen by JMMP workgroup for the HPGE test in comparison with the one used by Siddorn & Furner 2012.

### 3.2 Experiments table

| EXP NAME  | INIT. COND. | VERT. COORD. |
|-----------|-------------|--------------|
| SF12_sf12 | Siddorn&Furner 2012  | sf12 | 
|           | eq. pag 10 (SF12)    |      | 
| SF12_zps  | Siddorn&Furner 2012  | zps  | 
|           | eq. pag 10 (SF12)    |      |
| JMMP_sf12 | JMMP off-shelf summer| sf12 | 
|           | prof. (nn_tsd_zone=2)|      |
| JMMP_zps  | JMMP off-shelf summer| zps  | 
|           | prof. (nn_tsd_zone=2)|      |

### 3.3 NEMO setting

Exactly the same as in section 2.3.

### 3.4 Initial conditions

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/T_1D_sf_profiles.png" width="400" height="500" />

Fig.6 Siddorn & Furner 2012 (SF12, in blue) and JMMP summer off-shelf (JMMP, in red) temperature vertical profiles used to initialise the HPGE tests.

### 3.5 Results & Conclusions
 
As we were expecting, HPGE with the JMMP IC are higher, both in terms of maximum and basin averaged spurious currents (see Fig. 7 and 8). This is due to the fact that the more realistic JMMP T&S IC presents stronger vertical gradients than the analytical SF12 IC. 

To note that: 

+ When using  s-levels max spurious currents with the SF12 IC are larger the ones obtained initialising the model with the JMMP IC (see Fig. 7).
+ In the case of zps levels, maximum currents are around 5 mm/s (see Fig. 8), below 1 cm/s in agreement with previous literature.

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/IC_sf_timeseries_Umax.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/IC_sf_timeseries_Umean.png" width="400" height="200" />

Fig.7 Hourly timeseries of maximum (left) and mean (right) spurious currents after 180 h of AMM7-CO6.2 with sf12 levels initialised with the SF12 (in blue) or the JMMP (in red) initial conditions. 

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/IC_zp_timeseries_Umax.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/IC_zp_timeseries_Umean.png" width="400" height="200" />

Fig.8 The same as Fig.7 but for zps levels.

## 4. DYNsf12 EXPERIMENTS

### 4.1 Aim 
To assess the impact of different settings for the lateral viscosity on the HPGE.

### 4.2 Experiments table
| EXP NAME            | LAP. VISC. [m2/s] | BILAP. VISC [m4/s] | LAP. DIR. | BILAP. DIR. | LAP. SMAG. [m2/s] | BILAP. SMAG [m4/s] | COMMENTS |
|---------------------|------------|--------------|-----------|-------------|------------|-------------|---------------------------------|
| JMMP_sf12_CO5       | 30.        | -1e10 | geopot.   | model levels| -           |  -          | Setting of Siddorn & Furner 2012 and O'Dea et al. 2017| 
| JMMP_sf12_CO5_smag  | 10.        | -1e3  | geopot.   | model levels| Max visc=30.| Max visc=-1.e10 | |
| JMMP_sf12_LPL       | 30.        | -     | geopot.   | -           | -           | -               | Blows up @ day 9 |
| JMMP_sf12_BLP       | -          | -1e10 | -         | model levels| -           | -               | |
| JMMP_sf12_LPL_smag  | 10.        | -     | geopot.   | -           | Max visc=30.| -               | Blows up @ day 8 |
| JMMP_sf12_BLP_smag  | -          | -1e3  | -         | model levels| -           | Max visc=-1.e10 | |

### 4.3 NEMO setting
The same of SF12 experiments a part from the lateral viscosity.  

### 4.4 Initial Condition
JMMP off-shelf summer T&S vertical profiles 

### 4.5 Results and Conclusions

+ Enda reports too high diapycnal mixing in realistic run using only bi-laplacian viscosity. Sensitivity experiments showed that when combined with Laplacian viscosity (acting horizontally) issues are mitigated. 
+ As shown in Fig. 9, using only bi-laplacian (with or without Smagorinsky) viscosity (red and magenta lines) allows to obtain maximum and mean spurious currents slightly larger than those of a run using both laplacian and a bi-laplacian (with or without Smagorinsky) viscosity (black and green lines).
+ Models using only Laplacian viscosity are unstable.

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/DYN_sf_timeseries_Umax.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/DYN_sf_timeseries_Umean.png" width="400" height="200" />

Fig.9 Hourly timeseries of maximum (left) and mean (right) spurious currents after 180 h of AMM7-CO6.2 with sf12 levels using different settings for the lateral viscosity. 

### 4.6 Comparison NEMO4 - NEMO3.6

We compare the maximum currents obtained in the JMMP_sf12_BLP_smag experiments with the ones obtained in a similar experiment using NEMO4.0.1.
As we can see, with NEMO4.0.1 the average maximum error is ~0.8 m/s while with NEMO3.6 it is ~1.5 m/s.

<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/DYN_BLP_smag_sf_timeseries_Umax.png" width="400" height="200" />
<img src="http://gws-access.jasmin.ac.uk/public/jmmp_collab/AMM7/outputs/hpge_sensitivity/DYN_BLP_smag_sf_timeseries_Umax_NEMO4.png" width="400" height="200" />

Fig.10 Hourly timeseries of maximum spurious currents after 180 h of the model using NEMO3.6 (left) and the one using NEMO4.0.1 (right). 