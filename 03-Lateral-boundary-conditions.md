Add lateral boundary conditions.

The pybdy python package is used to create the boundary conditions. 

1. install pybdy, following instructions in repo readme: https://github.com/NOC-MSM/pyBDY

2. Create a mask file for the source grids. This contains tmask, umask and vmask variables with dimensions ["t", "depth", "y", "x"]. The masks should be 1 at valid wet points and 0 at dry points. See python code gen_parent_mask.py to do this when using GO8 as the source.

3. create a source coordinates file. This contains the lat and lon on the [t,u,v] grids and the depth on t levels for the source grid. See python code gen_parent_mask.py to do this when using GO8 as the source.