A first test is to run the model without any surface forcing, terrestrial forcing or lateral boundary forcing. 

For this we select a namelist that has turned these options off and selected a user defined state that initialises the model with a horizontally uniform temperature and salinity profile and zero surface forcing. 

The ocean is initially at rest, stably stratified and subject to no forcing, therefore the ocean should remain in a state of no motion. This, in reality, will not be the case due to spurious currents resulting from the horizontal pressure gradient scheme. 

1. Link the namelist_cfg to the unforced configuration
```
cd $AMM7_DIR/EXP_UNFORCED
ln -s $AMM7_DIR/INPUTS/NAMELISTS/namelist_cfg_unforced namelist_cfg
```
2. Add the required files to the MY_SRC directory. These files modify the source code to set the surface forcing to zero and initialise the model with a stably stratified and horizontally uniform density profile. Following Siddorn & Furner (2013) (http://dx.doi.org/10.1016/j.ocemod.2013.02.001) we have used a constant salinity and depth dependent temperature profile for this.
```
cd $AMM7_DIR/MY_SRC
cp $AMM7v420/usrdef_istate.F90 .
cp $AMM7v420/usrdef_sbc.F90 .
```
3. Recompile 
```
cd $NEMO_DIR
./makenemo -m X86_ARCHER2-GNU -r AMM7 -j 16 
ln -s /work/n01/shared/nemo/xios-trunk-gnu/bin/xios_server.exe $AMM7_DIR/EXP00/xios_server.exe
```
4. Submit a job
```
cd $AMM7_DIR/EXP_UNFORCED
sbatch runscript.slurm
```
5. Hopefully this ran and you can open the run.stat.nc output file to see the size of the max zonal velocity in the domain each timestep. 
