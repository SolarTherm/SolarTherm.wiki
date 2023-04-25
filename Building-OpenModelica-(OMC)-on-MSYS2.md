An attempt at building OpenModelica on MSYS2, maximising reuse of provided packages, and without OMDev, such that we can build and test in Github Actions. See also the [official instructions](https://github.com/OpenModelica/OpenModelica/blob/master/OMCompiler/README.Windows.md). See also [these additional instructions](https://github.com/OpenModelica/OpenModelica/issues/9509#issuecomment-1282205766).

## Install MSYS2

Install MSYS2 the usual way. Open up an MSYS2 UCRT64 window. It might also work with MSYS2 MINGW64 or with MSYS2 CLANG64, but I didn't yet try.

## Installed needed MSYS2 packages:
```
pacman -S --needed {git,wget,zip,unzip,tar,make,diffutils,patch,autoconf,automake,m4,pkg-config,libtool,flex,bison} \ 
  ${MINGW_PACKAGE_PREFIX}-{toolchain,curl,opencl-headers,openblas,clang,gcc-fortran,cmake,ccache,binutils,pkgconf, \
  python,python-pip,python-wheel,dlfcn,msmpi,lpsolve,hdf5,expat,ncurses,readline,sundials,doxygen,boost}
```

## Clone the repo
The step below assumes you have already set up an SSH key to access Github. If not, you can use `https://github.com/OpenModelica/OpenModelica.git` in the bit after `clone`, should work fine:
```
cd
git clone git@github.com:OpenModelica/OpenModelica.git openmodelica --recursive
```

Set up a destination folder
```
mkdir ~/.local
```
Build `omc`:
```
cd ~/openmodelica
mkdir build-ucrt64
cd build-ucrt64
cmake ../ -Wno-dev -G "MSYS Makefiles" -DCMAKE_INSTALL_PREFIX=$HOME/.local -DOM_ENABLE_GUI_CLIENTS=OFF
make -j4 omc
```

Note that these instructions currently result in 'success' from the build, but nothing has been installed yet. Running

```
cmake --install . --component omc
```

Seems to work. Testing it currently.

One immediately obvious thing is that the following script:

```modelica
installPackage(Modelica,"3.2.3")
```

gives output as follows:

```
$ omc myscript.mos
We could not find some needed MINGW paths in $OPENMODELICAHOME or $OMDEV. Searched for paths:
        C:/msys64/ucrt64\tools\msys\mingw64\bin [not found]
        C:/msys64/ucrt64\tools\msys\mingw64\lib\gcc\x86_64-w64-mingw32\12.2.0 [not found]
true
```

So it appears to work, but it gives an error message that makes testing for success problematic/unreliable.

Note that the above steps are without `OMDev`, and also without installing Java.
