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

     Then, open /etc/nsswitch.conf in the directory of the MSYS2 package that you installed (e.g. C:\msys64\etc\nsswitch.conf), and change

         >> passwd: files #db
         >> group: files #db

   - To install the required MSYS2 and Python packages that OpenModelica needs (be careful to copy the full lines of text, and paste them into your MSYS2 Window by right-clicking and selecting 'Paste'). Please note that the `pacman` command will ask you to confirm that you want all of the member packages of the 'toolchain' (you do want them) and then to confirm that you want to install a total of (currently) 172 dependency packages (yes, you do!):

         $ pacman -S git svn wget zip unzip tar make diffutils patch autoconf automake m4 pkg-config libtool bison mingw-w64-x86_64-{toolchain,opencl-headers,openblas,gcc,binutils,cmake,extra-cmake-modules,hdf5,python3,python-pip,python-numpy,python-scipy,python-matplotlib}
         $ /mingw64/bin/python -m pip install solsticepy DyMat openpyxl

## Download and unzip OpenModelica compiler and libraries

We have prepared a tarball containing the OpenModelica compiler (version 1.14) as well as the core set of Modelica libraries (version 3.2.2), which are not yet available directly in MSYS. You can alternatively download and install the full Windows installer for OpenModelica -- we have not provided instructions for that approach, but [see here](https://openmodelica.org/download/download-windows).

In your MinGW 64-bit command window:

    $ cd ~
    $ mkdir ~/.local
    $ tar zxv -C ~/.local < <(wget "https://cloudstor.aarnet.edu.au/plus/s/BktvwWvCdgboDY6/download" -q -O-)

## Install SolarTherm

Once the above steps are completed, the steps follow the same as for the Linux instructions:

    $ cd ~
    $ git clone https://github.com/solartherm/solartherm.git solartherm
    $ cd solartherm
    $ cmake -DCMAKE_INSTALL_PREFIX=$HOME/.local -G 'MSYS Makefiles' .
    $ make
    $ make -j4 install


## Run SolarTherm models
    $ cd ~/solartherm/examples
    $ . ../src/env/st_local_env
    $ st_simulate SimpleSystem.mo

There will be various output from the above command, but near to the end, you should see the following calculated results (as of the version of Oct 2020):

    index,epy (MWh/year),lcoe ($/MWh),capf (%),srev ($)
    0, 352.558326091, 96.4900803985, 40.246384257, 16518.5840944

which indicates a calculated levelised cost of energy (LCOE) of 96.49 USD/MWh.

## Install a text editor

Now that you have SolarTherm up and running, you will want to view and edit some model files. 

If you already have a text editor that you like on Windows, you can use that to edit the Modelica `.mo` files. If not, we suggest Notepad++, and an extra step which is required to give you syntax highlighting of Modelica files:

1. Download the latest 64-bit installer for Notepad++. As of writing, it was [npp.7.9.Installer.x64.exe](https://github.com/notepad-plus-plus/notepad-plus-plus/releases/download/v7.9/npp.7.9.Installer.x64.exe).
2. Open Notepad++ and check that it works!
3. Open [Modelica.xml](https://is.gd/WZn3N5) in your browser, then copy and paste the text into Notepad++.
4. Save the file as `Modelica.xml` in the directory `%APPDATA%/Notepad++/userDefinedLangs` then restart Notepad++.
5. To test this, open the file `c:\msys64\home\yourname\solartherm\examples\SimpleSystem.mo` and it should come up in colourful text, not black and white. You may have to choose 'Modelica' from the Language menu.
