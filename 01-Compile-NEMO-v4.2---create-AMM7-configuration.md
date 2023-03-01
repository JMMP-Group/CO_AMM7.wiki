TODO @jdha is making a fancy script

The following is an example of how to compile NEMO v4.2 on Archer2 and create the AMM7 configuration. The script will do this for you but the following will unpick the key part of what the script is doing to get NEMO running (which is good to know).

## Get NEMO
1. Once connected to Archer2
2. Create the directory a variable and git clone the NEMO v4.2.0 repository
```
export BASE_DIR=/work/n01/n01/<username>/NEMO
mkdir $BASE_DIR
cd $BASE_DIR
git clone --branch 4.2.0 https://forge.nemo-ocean.eu/nemo/nemo.git nemo_4.2.0 
```
## Create the AMM7 configuration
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
5.
3. Add the xml and namelist files to the EXPO






