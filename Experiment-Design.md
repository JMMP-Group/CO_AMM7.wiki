
Introduce domain_cfg

Current tests have used the following domain_cfg files:

* domain_cfg_sf_L51_r24, 
* domain_cfg_sf_L51_r10,
* domain_cfg_sz_L51_r10_s26,
* domain_cfg_sh_L51_r10, 
* domain_cfg_MEs_L51_r10-04, 
* domain_cfg_MEs_L51_r10-04_rho,
* domain_cfg_MEs_L51_r10-07, 
* domain_cfg_MEs_L51_r10-07_rho, 
* domain_cfg_MEs_L75_r10-04
* domain_cfg_MEs_L75_r10-04_rho, 
* domain_cfg_MEs_L75_r10-07, 
* domain_cfg_MEs_L75_r10-07_rho

This will be reduced to (provisionally)

* domain_cfg_sf_L51_r24, 
* domain_cfg_sf_L51_r10, 
* domain_cfg_sz_L51_r10_s26,
* domain_cfg_sh_L51_r10, 
* domain_cfg_MEs_L51_r10-07, 
* domain_cfg_MEs_L51_r10-07_rho,
* domain_cfg_MEs_L75_r10-07

L51 vs L75

forcing data:

[JMMP-COLLAB](http://gws-access.ceda.ac.uk/public/jmmp_collab/)

Overview of setup script

Idea of Ensemble run with a generic input data set that is interpolated at run time

## Pressure Gradient

Four test cases:

- Summer on shelf
- Summer off shelf
- Winter on shelf
- Winter off shelf

## Re-analysis


## Slope-current / Ekman Drain 
(proposed by [@oceandie](https://github.com/oceandie))

- Experiment with winter-time clamped T/S (i.e. no tracer advection/diffusion). No SBCs.

Some first thoughts from [@jdha](https://github.com/jdha):

Question: how to treat LBCs? Could use Flather barotropic LBCs (set to zero - but should allow radiation), ZeroGrad baroclinic LBCs, T/S clamped (specified == initicd). What I'm not clear on is the barotropic boundary condition - if we set it (along with SSH) then we could drive a flow - if we don't then we could possibly drive an unrealistic flow around the boundary.

Extending the experiment:
- Add in mean wind forcing to quantify the change in overturning on the shelf 
- Extending this further with a summer time experiment (with and without wind) to look at the impact of stratification on the slope current and hence cross shelf break exchange
- Also look under different large scale regime shifts (e.g. the north-south density gradient changed quite a lot  between NAO +/- early to late 90s)

https://journals.ametsoc.org/doi/pdf/10.1175/JPO-D-19-0134.1