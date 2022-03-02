## Compile JETSCAPE properly on Nersc

_Thanks [Weiyao](https://github.com/keweiyao) and [Wenkai](https://github.com/KevinVan720) for helping me figure out this solution._

- Modify `.bashrc.ext` in the home directory. Every time login to Nersc, command lines in `.bashrc.ext` will be automatically operated. Remember to load required modules and set required environment parameters in `.bashrc.ext`

My `.bashrc.ext` reads

        #begin .bashrc.ext
        [ -e $HOME/.dbgdot ] && echo "entering .bashrc.ext" >&2

        alias ls='ls --color=auto'
        alias grep='grep --color=auto'

        export PATH="/global/common/software/m2730/td115/pythia8235/bin:/usr/common/software/darshan/3.1.4/bin:/usr/common/software/altd/2.0/bin:/usr/common/software/bin:/usr/common/mss/bin:/usr    /common/nsg/bin:/global/common/software/m2730/wk42/bin:/opt/cray/pe/mpt/7.7.0/gni/bin:/opt/cray/rca/2.2.18-6.0.7.0_33.3__g2aa4f39.ari/bin:/opt/cray/alps/6.6.43-6.0.7.0_26.4__ga796da3.ari    /sbin:/opt/cray/job/2.2.3-6.0.7.0_44.1__g6c4e934.ari/bin:/opt/cray/pe/craype/2.5.14/bin:/opt/intel/compilers_and_libraries_2018.1.163/linux/bin/intel64:/opt/ovis/bin:/opt/ovis/sbin:/usr/    syscom/nsg/sbin:/usr/syscom/nsg/bin:/opt/cray/pe/modules/3.2.10.6/bin:/usr/local/bin:/usr/bin:/bin:/usr/bin/X11:/usr/games:/usr/lib/mit/bin:/usr/lib/mit/sbin:/opt/cray/pe/bin:/opt/cray/pe/hdf5/1.10.5.2/INTEL/19.0/bin:$PATH"

        export PYTHIA8=/global/common/software/m2730/td115/pythia8235
        export PYTHIA8DATA=$PYTHIA8/share/Pythia8/xmldoc
        export BOOST_ROOT=/global/common/software/m2730/td115/boost1.64.0
        export LANG='en_US.UTF-8'  # or any other UTF-8 language

        module load cray-hdf5
        module load root
        module load gsl

        [ -e $HOME/.dbgdot ] && echo "exiting .bashrc.ext" >&2
        #end .bashrc.ext

- Modify JETSCAPE compile file `JETSCAPE/CMakeLists.txt` to properly find the path to `HDF5`. In the past, I could successfully compile JETSCAPE without modifying `JETSCAPE/CMakeLists.txt`. However, it does not work any more, probably due to some system updates on Nersc side. A quick way to fix this is to copy the hdf5 part from [Trento](https://github.com/keweiyao/trento3d) `CMakeLists.txt` to JETSCAPE `CMakeLists.txt`. The part related to HDF5 should be like

        message("Looking for HDF5 ...")
        message("${HDF5_ROOT}")
        # Read HDF5_ROOT either as a CMake option or environment variable.
        if(NOT HDF5_ROOT)
            set(HDF5_ROOT $ENV{HDF5_ROOT})
            set(HDF5_FOUND TRUE)
        endif()
 
        # If HDF5_ROOT was set, search for the header and libraries in that location,
        # otherwise try to extract the locations from the h5c++ compiler wrapper.
        set(HDF5_INCLUDE_HINT "${HDF5_ROOT}/include")
        set(HDF5_LIBRARY_HINT "${HDF5_ROOT}/lib")

        # Find all required HDF5 components.
        find_path(HDF5_INCLUDE_DIRS H5Cpp.h HINTS ${HDF5_INCLUDE_HINT})
        find_library(HDF5_CXX_LIB hdf5_cpp HINTS ${HDF5_LIBRARY_HINT})
        find_library(HDF5_C_LIB hdf5 HINTS ${HDF5_LIBRARY_HINT})
        find_library(ZLIB z)

        # Report HDF5 status and set relevant variables if found.
        include_directories(${HDF5_INCLUDE_DIRS})
        set( CMAKE_CXX_FLAGS  "${CMAKE_CXX_FLAGS} -DUSE_HDF5" )
        set( _hdf5_libs ${HDF5_CXX_LIB} ${HDF5_C_LIB} ${ZLIB} ${HDF5_HL_LIBRARIES})
        message(STATUS "HDF5 include dir and libs : ${HDF5_INCLUDE_DIRS} ${_hdf5_libs} ")

## Submit jobs to Nersc using TaskFarmer
TaskFarmer is a workflow manager on NERSC to coordinate single or multicore tasks. To apply TaskFarmer, we can write the submission file as

    #!/bin/bash
    #SBATCH -n 48 -c 64
    #SBATCH --time=10:00:00
    #SBATCH --qos=regular
    #SBATCH --mail-type ALL
    #SBATCH --mail-user xxx@xx.xx
    #SBATCH --constraint=haswell
    #SBATCH --output /global/cscratch1/sd/%u/slurm/%x-%j.out
    #SBATCH --error  /global/cscratch1/sd/%u/slurm/%x-%j.err
    
    export PATH=$PATH:/usr/common/tig/taskfarmer/1.5/bin:$(pwd)
    export THREADS=32
    cd /global/homes/t/td115/JETSCAPE3.4/JETSCAPE/build
    runcommands.sh tasks_list.txt

We use `tasks_list.txt` to break down a big job into multiple smaller tasks. A typical `tasks_list.txt` reads

    #!/usr/bin/env bash
    
    cd /global/homes/t/td115/JETSCAPE3.4/JETSCAPE/build && python3 AA_wrapper.py --task 0 --pTHatMin 1.000000 --pTHatMax 2.000000
    cd /global/homes/t/td115/JETSCAPE3.4/JETSCAPE/build && python3 AA_wrapper.py --task 0 --pTHatMin 2.000000 --pTHatMax 3.000000
    ...

, where `AA_wrapper.py` is the python file to run JETSCAPE with proper parameters. 

I write `AA_wrapper.py` for Tequila as

    #!/usr/bin/env python
    
    import os
    import xml.etree.ElementTree as ET
    import argparse
    
    parser = argparse.ArgumentParser()
    parser.add_argument('--task', type=int, help='parse task number to output')
    parser.add_argument('--pTHatMin', type=float, help='parse minimum of pTHatBin')
    parser.add_argument('--pTHatMax', type=float, help='parse maximum of pTHatBin')
    args = parser.parse_args()
    
    new_pT_hat_min = args.pTHatMin
    new_pT_hat_max = args.pTHatMax
    task = args.task
    
    os.system('./runJetscape ../config/Tequila_%.6f_i%d.xml' %(new_pT_hat_min, task))

`config/Tequila_x_id.xml` is the configuration file for Tequila tasks. We use different configuration file for different tasks. 