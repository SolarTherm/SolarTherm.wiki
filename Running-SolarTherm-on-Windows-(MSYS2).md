## MSYS2

MSYS2 is a light-weight Linux-like environment that runs natively within Windows. For SolarTherm, we use MSYS2 as a command-line for running simulations and checking the results.

1. Install MSYS2 in Windows: https://www.msys2.org/#installation
2. Start the MSYS2 MinGW 64-bit command-line from the Start menu, and then type the commands as shown below.

   - To update system

         $ pacman -Syu
         $ pacman -Su

   - To install the required MSYS2 and Python packages that OpenModelica needs (be careful to copy the full lines of text, and paste them into your MSYS2 Window by right-clicking and selecting 'Paste')

         $ pacman -S git svn wget zip unzip tar make diffutils patch autoconf automake m4 pkg-config libtool bison mingw-w64-x86_64-{toolchain,opencl-headers,openblas,gcc,binutils,cmake,extra-cmake-modules,hdf5,python3,python-pip,python-numpy,python-scipy,python-matplotlib}
         $ /mingw64/bin/python -m pip install solsticepy DyMat

## Download OMC_and_MSL .tar and unzip the folder

We have prepared a tarball containing the OpenModelica compiler as well as the core set of Modelica libraries, which up to now are not available directly in MSYS. You can alternatively download and install the full Windows installer for OpenModelica -- we have not provided instructions for that approach.

In your MinGW 64-bit command window:

    $ cd ~
    $ mkdir ~/.local
    $ wget xxxxxx
    $ tar zxvf xxxxxx ~/.local

## Install SolarTherm

Once the above steps are completed, the steps follow the same as for the Linux instructions:

    $ cd ~
    $ mkdir solartherm
    $ cd solartherm
    $ git clone https://github.com/SolarTherm/SolarTherm.git .
    $ cmake -DCMAKE_INSTALL_PREFIX=$HOME/.local -G 'MSYS Makefiles'
    $ make
    $ make -j4 install

## Run SolarTherm models
    $ cd ~/solartherm/examples
    $ . ../src/env/st_local_env
    $ st_simulate SimpleSystem.mo
