There are two recommend ways to run SolarTherm models on a Windows system:

1. via OMEdit

    OpenModelica Connection Editor (OMEdit) is a friendly graphical user interface that provides the users with easy‐to‐use model creation, connection editing, simulation of models, and plotting of results. More details [here](https://is.gd/VkEQJn). More instruction can be seen in the end of this document. 

    OMEdit is easy to use for establishing models and building connections, but does not support financial calculations and optimisations. We normally use OMEdit for new model development, checking and debugging models, and demonstrating performance. We use `st` tools in the command-line environments to perform financial evaluation, optimisation, and uncertainty quantification (see it below).

2. via MSYS2

    MSYS2 is a light-weight Linux-like environment that runs natively within Windows. We use MSYS2 as a command-line for running simulations, post processing and checking the results using the `st` tools. More examples of what can be done with the various `st` tools is available [here](http://solartherm.readthedocs.io/en/latest/usage.html). 

An instruction of installing MSYS2, building and running SolarTherm on Windows is shown in the following sections. 
    
    
## MSYS2

Installing it will require downloading of about 250 MB, and about 2 GB of free disk space. 

1. Download and install MSYS2 on Windows: https://www.msys2.org/#installation

2. Start the MSYS2 MinGW 64-bit command-line from the Start menu, as shown below:

[[https://github.com/solartherm/solartherm/blob/master/doc/img/msys2-install-MSYS2.png|alt=Screenshot]]

3. Install pacboy

Copy the commands in the boxes below into the MSYS2 MinGW window

```sh
pacman -S pactoys
```
[[https://github.com/solartherm/solartherm/blob/master/doc/img/msys2-install-pacboy.png|alt=Screenshot]]

4. Install the required MSYS2 and Python packages 

* Be careful to copy the full lines of text, and paste them into your MSYS2 MinGW Window. 
* Please note that the `pacboy` command will ask you to confirm that you want all of the member packages of the 'toolchain' (you do want them) and then to confirm that you want to install a total of (currently) 172 dependency packages (yes, you do!):

```sh
pacboy -S git: svn: wget: zip: unzip: tar: make: diffutils: patch: autoconf: automake: m4: pkg-config: libtool: bison: toolchain:p opencl-headers:p openblas:p hdf5:p python:p python-pip:p python-wheel:p python-pyzmq:p python-numpy:p python-scipy:p python-matplotlib:p python-pytest:p python-colorama:p python-openpyxl:p python-greenlet:p python-pyzmq:p glpk:p msmpi:p
```
5. Install Python dependencies

```sh
python3 -m pip install scons DyMat pyswarm cma deap scoop solsticepy 
```

## Install OpenModelica (OM) and Modelica Standard Library (MSL)

We have prepared a tarball containing the OpenModelica compiler (version 1.19) as well as the core set of Modelica libraries (version 3.2.2), which are not yet available directly in MSYS. Copy and paste the following commands line-by-line in the MSYS2 MinGW window to complete the installation.

```sh
mkdir ~/omc-repo && cd ~/omc-repo         
wget -qO- "https://cloudstor.aarnet.edu.au/plus/s/ex7S4y8QzlDjQCY/download" | bsdtar -xvf- 
echo -e "[openmodelica]\nSigLevel=Never\nServer=file://$PWD" >> /etc/pacman.conf 
pacboy -Sy --noconfirm omc:p openmodelica-msl:p 
omc --version
```
You would expect the following outputs (see the figure attached):
[[https://github.com/solartherm/solartherm/blob/master/doc/img/msys2-install-om-msl.png|alt=Screenshot]]

You can alternatively download and install the full Windows installer for OpenModelica -- we have not provided instructions for that approach, but [see here](https://openmodelica.org/download/download-windows).

## Install Solstice ray-tracing program

SolarTherm is integrated with [Solstice](https://www.meso-star.com/projects/solstice/solstice.html) ray-tracing program to perform heliostat field design and optical performance simulations etc. You have installed the 'solsticepy' Python package in the previous installation process. The following are the steps to install the Solstice program:

1. Download the installer from [here](https://github.com/anustg/solstice-scripts/releases/download/v0.9.0-3/solstice-0.9.0.exe) 
2. Follow the steps in the installer to install Solstice. You can install it anywhere on your local computer. The function in `solsticepy` will find it automatically later. More information about `solsticepy` is available [here](https://github.com/anustg/solstice-scripts)

To find out whether Soltice is successfully installed, the following command can be used in the MSYS2 MinGW window

```sh
python3 -c "import solsticepy;print(solsticepy.find_prog('solstice'))"
```

An expected output would be:
[[https://github.com/solartherm/solartherm/blob/master/doc/img/msys2-find-solstice.png|alt=Screenshot]] 


## Install MPIEXEC

SolarTherm runs on parallel processors to accelerate simulations. Copy and paste the following commands into the MSYS2 MinGW Window to install mpiexec:

```sh
wget https://github.com/microsoft/Microsoft-MPI/releases/download/v10.1.1/msmpisetup.exe 
start msmpisetup.exe -unattend -force 
```
To test if mpiexec is successfully installed, try the following commands:

```sh
export PATH=$PATH:~/.local/bin
export PATH="$PATH:/c/Program Files/Microsoft MPI/Bin"
mpiexec
mpicc --version
```

## Install DAKOTA

SolarTherm is integrated with [DAKOTA](https://dakota.sandia.gov) software to run more advanced optimisation and sensitivity simulations. Copy and paste the following commands into the MSYS2 MinGW Window to install DAKOTA. The default version of DAKOTA in this installation is version 6.17.0, but you can change it to any other versions by changing the version number (DAKVER).

```sh
export DAKPLAT=windows.Windows.x64
export DAKVER=6.17.0
export PKGN=dakota-${DAKVER}-release-public-${DAKPLAT}-cli
cd ~
mkdir -p dakota-tmp 
wget "[https://github.com/snl-dakota/dakota/releases/download/v${DAKVER}/${PKGN}.zip](https://github.com/snl-dakota/dakota/releases/download/v$%7BDAKVER%7D/$%7BPKGN%7D.zip)" 
cd dakota-tmp 
unzip ~/$PKGN 
mkdir -p ~/.local 
cp -R $PKGN/* ~/.local/       
```
To test if DAKOTA is successfully installed, try the following commands: 
```sh   
export PATH=$PATH:~/.local/bin
dakota --version		
```

You should see something that is similar to the following:

      Dakota version 6.17 released Nov. 15 2022.
      Repository revision a32262a0e (2022-11-09) built Nov 11 2022 13:54:06.

       
## Build and install SolarTherm

Copy and paste the following in the MSYS2 MinGW window:

```sh
cd ~ && git clone https://github.com/SolarTherm/SolarTherm.git solartherm 
cd solartherm
export PATH=$PATH:~/.local/bin 
scons 
scons install 
```

## Run SolarTherm models
```sh
export PATH=$PATH:~/.local/bin
export PATH="$PATH:/c/Program Files/Microsoft MPI/Bin"
st env
cd ~/solartherm/examples
st_simulate SimpleSystem.mo
```

There will be various output from the above command, but near to the end, you should see the following calculated results (as of the version of Aug 2021):

    index,epy (MWh/year),lcoe ($/MWh),capf (%),srev ($)
    0,352.5583260914928,96.49008039854246,40.24638425701973,16518.584094444195

which indicates a calculated levelised cost of energy (LCOE) of 96.49 USD/MWh.

## View and modify models

Now that you have SolarTherm up and running, you will want to view and edit some model files. You would have different ways to do so. Some options are shown below.

1. OMEdit

    OpenModelica Connection Editor (OMEdit) is an advanced open source user friendly graphical user interface that provides the users with easy‐to‐use model creation, connection editing, simulation of models, and plotting of results. More details [here](https://is.gd/VkEQJn).

    Download of v1.17 final version is available [here](https://build.openmodelica.org/omc/builds/windows/releases/1.17/final/64bit/OpenModelica-v1.17.0-64bit.exe).

    An instruction of running SolarTherm via OMEdit is available [here\(https://github.com/SolarTherm/SolarTherm/wiki/Running-SolarTherm-via-OMEdit).

2. A text editor

    If you already have a text editor that you like on Windows, you can use that to edit the Modelica `.mo` files. If not, we suggest Notepad++ and an extra step which is required to give you syntax highlighting of Modelica files:

    1. Download the latest 64-bit installer for Notepad++. As of writing, it was [npp.7.9.Installer.x64.exe](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v7.9/npp.7.9.Installer.x64.exe).
    2. Open Notepad++ and check that it works!
    3. Open [Modelica.xml](https://is.gd/WZn3N5) in your browser, then copy and paste the text into Notepad++.
    4. Save the file as `Modelica.xml` in the directory `%APPDATA%/Notepad++/userDefinedLangs` then restart Notepad++.
    5. To test this, open a modelica model file, for example `c:\msys64\home\yourname\solartherm\examples\SimpleSystem.mo`, and it should come up in colourful text, not black and white. You may have to choose 'Modelica' from the Language menu.

3. Visual Studio

   Visual Studio is easy to be installed via the Microsoft App store on a Windows 11 system. You can also have a Modelica `.mo` file in a highlighted colourful text by selecting/downloading a `Modelica` language option in Visual Studio.



## Optional external software packages/libraries 

This section is supposed to introduce the additional software packages/libraries that have been integrated with SolarTherm for more advanced system modelling. The external packages are listed below for a glance. `Solstice` and `Dakota` have been introduced in the sections above. Detailed instructions on installation and application of the other packages will be added in future.

* [Solstice](https://www.meso-star.com/projects/solstice/solstice.html) (for Monte-Carlo ray tracing simulations)
* [Dakota](https://dakota.sandia.gov/) (for optimisation and uncertainty quantification)
* [glpk](https://www.gnu.org/software/glpk/) (for linear programming)
* [gsl](https://www.gnu.org/software/gsl/) GNU Scientific Library (for Kriging surrogate models)
* [SSC](https://github.com/NREL/ssc) SAM simulation core (for surrogate models)
* [TensorFlow C API](https://www.tensorflow.org/install/lang_c) (for deploying surrogate models inside SolarTherm)



