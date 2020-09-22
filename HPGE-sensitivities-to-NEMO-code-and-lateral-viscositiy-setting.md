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

