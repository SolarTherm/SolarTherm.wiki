## MSYS2

MSYS2 is a light-weight Linux-like environment that runs natively within Windows. Installing it will require downloading of about 250 MB, and about 2 GB of free disk space. For SolarTherm, we use MSYS2 as a command-line for running simulations and checking the results.

1. Install MSYS2 in Windows: https://www.msys2.org/#installation
2. Start the MSYS2 MinGW 64-bit command-line from the Start menu, and then type the commands as shown below (without the '$' prompt!)

   - To update system

         $ pacman -Syu
         $ pacman -Su

   - To make the installation process move faster, you should generate the group and passwd files on the host by the following commands

         $ mkpasswd -l -c > /etc/passwd
         $ mkgroup -l -c > /etc/group

     Then, open /etc/nsswitch.conf in the directory of the MSYS2 package that you installed (e.g. C:\msys64\etc\nsswitch.conf), using a text editor, and change

         >> passwd: files #db
         >> group: files #db

   - Install the required MSYS2 and Python packages that OpenModelica needs (be careful to copy the full lines of text, and paste them into your MSYS2 Window). Please note that the `pacman` command will ask you to confirm that you want all of the member packages of the 'toolchain' (you do want them) and then to confirm that you want to install a total of (currently) 172 dependency packages (yes, you do!):

         $ pacman -S --needed git svn wget zip unzip tar make diffutils patch autoconf automake m4 pkg-config libtool bison
         $ pacman -S --needed mingw-w64-x86_64-{toolchain,opencl-headers,openblas,gcc,binutils,hdf5,pkgconf,python,python-pip,python-wheel,python-pyzmq,python-numpy,python-scipy,python-matplotlib,glpk,msmpi}       
         $ python3 -m pip install scons DyMat cma solsticepy openpyxl colorama pytest

## Install OpenModelica

We have prepared a tarball containing the OpenModelica compiler (version 1.14) as well as the core set of Modelica libraries (version 3.2.2), which are not yet available directly in MSYS. You can alternatively download and install the full Windows installer for OpenModelica -- we have not provided instructions for that approach, but [see here](https://openmodelica.org/download/download-windows).

In your MinGW 64-bit command window:

    $ cd ~
    $ mkdir -p ~/.local
    $ tar zxv -C ~/.local < <(wget "https://cloudstor.aarnet.edu.au/plus/s/BktvwWvCdgboDY6/download" -q -O-)
  

## Install Solstice ray-tracing program

SolarTherm is integrated with [Solstice](https://www.meso-star.com/projects/solstice/solstice.html) ray-tracing program to perform heliostat field design and optical performance simulations etc. You have installed the 'solsticepy' Python package in the previous installation process. The following are the steps to install the Solstice program:
1. Download the installer: https://github.com/anustg/solstice-scripts/releases/download/v0.9.0-3/solstice-0.9.0.exe 
2. The installer will guide you through the steps required to install Solstice. You can install it anywhere on your local computer. The function in 'solsticepy' will find it automatically later.

More information about 'solsticepy' is available here: https://github.com/anustg/solstice-scripts


# Install MPIEXEC

SolarTherm runs on parallel processors to accelerate simulations. Copy and paste the following commands into the MSYS2 Window to install mpiexec:

        $ wget "https://github.com/microsoft/Microsoft-MPI/releases/download/v10.1.1/msmpisetup.exe"
        $ cmd /C "start msmpisetup.exe -unattend -force"

To test if mpiexec is successfully installed, try the following commands:

        $ export PATH=$PATH:~/.local/bin
        $ export PATH="$PATH:/c/Program Files/Microsoft MPI/Bin"
        $ mpiexec
        $ mpicc --version

## Install DAKOTA

SolarTherm is integrated with [DAKOTA](https://dakota.sandia.gov) software to run more advanced optimisation and sensitivity simulations. Copy and paste the following commands into the MSYS2 Window to install DAKOTA. The default version of DAKOTA in this installation is version 6.14.0, but you can change it to any other versions by changing the version number for DAKVER.

        $ export DAKPLAT=Windows.x64
        $ export DAKVER=6.14.0
        $ export PKGN=dakota-${DAKVER}-release-public-${DAKPLAT}-cli
        $ export DIRN=dakota-${DAKVER}.${DAKPLAT}
        $ cd ~
        $ mkdir -p dakota-tmp
        $ wget "https://dakota.sandia.gov/sites/default/files/distributions/public/${PKGN}.zip"
        $ cd dakota-tmp
        $ unzip ~/$PKGN
        $ cp -R $DIRN/* ~/.local/
        
To test if DAKOTA is successfully installed, try the following commands: 
       
        $ export PATH=$PATH:~/.local/bin
        $ dakota --version		

You should see something that is similar to the following:

        Dakota version 6.14 released May 17 2021.
        Repository revision 382229e53 (2021-05-12) built May 13 2021 01:29:57. 

       
## Install SolarTherm

Once the above steps are completed, the steps follow the same as for the Linux instructions:

    $ cd ~
    $ git clone https://github.com/solartherm/solartherm.git solartherm
    $ cd solartherm
    $ git checkout master
    $ export PATH=$PATH:~/.local/bin
    $ scons
    $ scons install

## Run SolarTherm models
    $ export PATH=$PATH:~/.local/bin
    $ st env
    $ cd ~/solartherm/examples
    $ st_simulate SimpleSystem.mo

There will be various output from the above command, but near to the end, you should see the following calculated results (as of the version of Aug 2021):

    index,epy (MWh/year),lcoe ($/MWh),capf (%),srev ($)
    0,352.5583260914928,96.49008039854246,40.24638425701973,16518.584094444195

which indicates a calculated levelised cost of energy (LCOE) of 96.49 USD/MWh.

## Install a text editor

Now that you have SolarTherm up and running, you will want to view and edit some model files. 

If you already have a text editor that you like on Windows, you can use that to edit the Modelica `.mo` files. If not, we suggest Notepad++, and an extra step which is required to give you syntax highlighting of Modelica files:

1. Download the latest 64-bit installer for Notepad++. As of writing, it was [npp.7.9.Installer.x64.exe](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v7.9/npp.7.9.Installer.x64.exe).
2. Open Notepad++ and check that it works!
3. Open [Modelica.xml](https://is.gd/WZn3N5) in your browser, then copy and paste the text into Notepad++.
4. Save the file as `Modelica.xml` in the directory `%APPDATA%/Notepad++/userDefinedLangs` then restart Notepad++.
5. To test this, open the file `c:\msys64\home\yourname\solartherm\examples\SimpleSystem.mo` and it should come up in colourful text, not black and white. You may have to choose 'Modelica' from the Language menu.


## Install OMEdit
OpenModelica Connection Editor (OMEdit) is an advanced open source user friendly graphical user interface that provides the users with easy‐to‐use model creation, connection editing, simulation of models, and plotting of results.
https://is.gd/VkEQJn

Download of v1.17 final version is available here: https://build.openmodelica.org/omc/builds/windows/releases/1.17/final/64bit/OpenModelica-v1.17.0-64bit.exe

An instruction of running SolarTherm via OMEdit is available here: https://github.com/SolarTherm/SolarTherm/wiki/Running-SolarTherm-via-OMEdit


## Install packages for surrogate modelling 

To be added.

