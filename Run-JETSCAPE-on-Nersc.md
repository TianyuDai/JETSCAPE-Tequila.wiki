## Compile JETSCAPE properly on Nersc

_Thanks to [Weiyao](https://github.com/keweiyao) and [Wenkai](https://github.com/KevinVan720) for helping me figure out this solution._

- Modify `.bashrc.ext` in the home directory. Every time login to Nersc, command lines in `.bashrc.ext` will be automatically operated. Remember to load required modules and set required environment parameters in `.bashrc.ext`

My `.bashrc.ext` reads

        #begin .bashrc.ext
        [ -e $HOME/.dbgdot ] && echo "entering .bashrc.ext" >&2

        alias ls='ls --color=auto'
        alias grep='grep --color=auto'

        export PATH="/global/common/software/m2730/td115/pythia8235/bin:/usr/common/software/darshan/3.1.4/bin:/usr/common/software/altd/2.0/bin:/usr/common/software/bin:/usr/common/mss/bin:/usr    /common/nsg/bin:/global/common/software/m2730/wk42/bin:/opt/cray/pe/mpt/7.7.0/gni/bin:/opt/cray/rca/2.2.18-6.0.7.0_33.3__g2aa4f39.ari/bin:/opt/cray/alps/6.6.43-6.0.7.0_26.4__ga796da3.ari    /sbin:/opt/cray/job/2.2.3-6.0.7.0_44.1__g6c4e934.ari/bin:/opt/cray/pe/craype/2.5.14/bin:/opt/intel/compilers_and_libraries_2018.1.163/linux/bin/intel64:/opt/ovis/bin:/opt/ovis/sbin:/usr/    syscom/nsg/sbin:/usr/syscom/nsg/bin:/opt/cray/pe/modules/3.2.10.6/bin:/usr/local/bin:/usr/bin:/bin:/usr/bin/X11:/usr/games:/usr/lib/mit/bin:/usr/lib/mit/sbin:/opt/cray/pe/bin:/opt/cray/p    e/hdf5/1.10.5.2/INTEL/19.0/bin:$PATH"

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

        import numpy as np
        indented code
        here we go