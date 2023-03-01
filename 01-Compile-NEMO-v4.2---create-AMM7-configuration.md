TODO @jdha is making a fancy script

The following is an example of how to compile NEMO v4.2 on Archer2 and create the AMM7 configuration. The script will do this for you but the following is just to explain the key parts of what the script is doing to get AMM7 running (which is good to know).


## Get NEMO
1. Once connected to Archer2
2. Create the directory a variable and git clone the NEMO v4.2.0 repository
```
export BASE_DIR=/work/n01/n01/<username>/NEMO
mkdir $BASE_DIR
cd $BASE_DIR
git clone --branch 4.2.0 https://forge.nemo-ocean.eu/nemo/nemo.git nemo_4.2.0 
```
## Compile NEMO and create the empty AMM7 configuration
AMM7 is not a reference configuration that ships with NEMO so we need to help create it
1. Create the configuration directory structure
```
export NEMO_DIR=$BASE_DIR/nemo_4.2.0 
export AMM7_DIR=$NEMO_DIR/cfgs/AMM7
mkdir $AMM7_DIR 
mkdir $AMM7_DIR/EXP00 
 
```
2. Add AMM7 to the work configurations list and set it as a physics only configuration (OCE module of NEMO). 
```
echo 'AMM7 OCE' >> $NEMO_DIR/cfgs/work_cfgs.txt 
```
3. Create the compiler flag key file that tells the compiler to use specific parts of the code base (See the manual for details on what these keys activate)
```
echo 'bld::tool::fppkeys key_nosignedzero key_xios key_qco' >> $AMM7_DIR/cpp_AMM7.fcm 
```
4. Load modules for the GNU compiler and compile NEMO while creating AMM7. Note that in general you need to first compile a version of XIOS (trunk recommended for V4.2) and compile NEMO linking to this install of XIOS. When you run a NEMO simulation you must use the same installation of XIOS. We can, however, skip installing XIOS on Archer2 if we choose because there is a shared version available on Archer2 that we can use and NEMO v4.2 helpfully ships with the compiler configuration files to use this shared version of XIOS. If you go down this route, as we do here, you can choose between the Cray and GNU compilers. Here we use the GNU option. See `/work/n01/shared/nemo/` for the shared XIOS versions and `$NEMO_DIR/arch/NOC/` for the compiler config files. 
```
module swap PrgEnv-cray/8.0.0 PrgEnv-gnu/8.1.0
module swap craype-network-ofi craype-network-ucx 
module swap cray-mpich cray-mpich-ucx 
module load cray-hdf5-parallel/1.12.0.7 
module load cray-netcdf-hdf5parallel/4.7.4.7 
module load libfabric 

cd $NEMO_DIR
./makenemo -m X86_ARCHER2-GNU -r AMM7 -j 16 
```
5. Link to XIOS (whenever you recompile NEMO you will need to do this again!)
```
ln -s /work/n01/shared/nemo/xios-trunk-gnu/bin/xios_server.exe $AMM7_DIR/EXP00/xios_server.exe
``` 
## Make a runnable AMM7 v4.2.0
1. Get the AMM7 v4.2.0 configuration repository
```
mkdir /work/n01/n01/<username>/NEMO_REPOS
cd /work/n01/n01/<username>/NEMO_REPOS
git clone --branch **TODO** AMM7_V4.2.0
export $AMM7v420=/work/n01/n01/<username>/NEMO_REPOS/AMM7_V4.2.0
```
2. Create a new experiment directory and link/add the files needed to run an AMM7 simulation
```
mkdir $AMM7_DIR/EXP_TEST
cd $AMM7_DIR/EXP_TEST
```
XML files
```
ln -s ../../SHARED/grid_def_nemo.xml grid_def_nemo.xml 
ln -s ../../SHARED/field_def_nemo-oce.xml field_def_nemo-oce.xml 
ln -s ../../SHARED/domain_def_nemo.xml domain_def_nemo.xml 
ln -s ../../SHARED/axis_def_nemo.xml axis_def_nemo.xml 
cp $AMM7v420/context_nemo.xml . 
cp $AMM7v420/iodef.xml . 
cp $AMM7v420/file_def_nemo-oce.xml . 
```
Namelists
```
cp $AMM7v420/namelist_cfg .
ln -s ../../SHARED/namelist_ref namelist_ref 
```
Inputs (there will be more for a realistic run)
```
cp $AMM7v420/domain_cfg .
```
Executables
```
ln -s ../EXP00/nemo nemo
ln -s ../EXP00/xios_server.exe xios_server.exe
```







