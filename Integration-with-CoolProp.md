# Ubuntu 16.04.6 LTS
Note: currently we are using the `stable` version of OpenModelica (i.e. '1.14.0-dev.01') until the version 1.14 `release` comes out. 

The compilation of one of the wrappers requires a few common dependencies, described here http://www.coolprop.org/coolprop/wrappers/index.html#wrapper-common-prereqs. They are:

* git (to interface with the CoolProp repository at https://github.com/CoolProp/CoolProp)
* python (to generate the header files and convert them to binary file)
* CMake (platform-independent software to generate makefiles)
* C++ compiler
* 7-zip

Some of these dependencies may already be installed on your machine, specially after [building SolarTherm](https://github.com/SolarTherm/SolarTherm/wiki/Building-SolarTherm). If not, you can run these line of code to set-up your system to install CoolProp:

```sudo apt-get install cmake git g++ p7zip libpython-dev```

The following instructions were adapted from CoolProp's URL: http://www.coolprop.org/coolprop/wrappers/SharedLibrary/index.html#shared-library. 

```sh
cd ~
# Check out the sources for CoolProp
git clone https://github.com/CoolProp/CoolProp --recursive
# Move into the folder you just created
cd CoolProp
# Make a build folder
mkdir build && cd build
# Generate builder (defaults to 64-bit on 64-bit machine)
cmake .. -DCOOLPROP_SHARED_LIBRARY=ON -DCMAKE_BUILD_TYPE=Release
# Build
cmake --build .
# Copy files
sudo cp libCoolProp.so /usr/lib
# Dynamic linking
pushd /usr/lib
sudo ln -sf libCoolProp.so libCoolProp.so.6
sudo ln -sf libCoolProp.so.6 libCoolProp.so.6.3.1dev
# Install the library
ldconfig -n -v /usr/lib
```
By the time this instructions were written, CoolProp version was v6.3.1. SolarTherm uses an external C wrapper to call the shared library by using the external function ``stprops.mo``, which maintains the structure of the high-level interface function ``PropsSI`` from CoolProp, therefore all properties and fluids keywords can be found at http://www.coolprop.org/coolprop/HighLevelAPI.html

To call the function stprops.mo, the following model is provided as an example:
```modelica
model CoolProp_example
	import SI = Modelica.SIunits;
	parameter String propOut = "T"; //Property output
	parameter String prop1 = "P";   //Property input 1
	parameter String prop2 = "H";   //Property input 2
	parameter String medium = "R744"; //Fluid
	parameter SI.Pressure p = 101325; //Property 1 value
	parameter SI.SpecificEnthalpy h = 505000; //Property 2 value

	SI.Temperature T(start=298.15);

equation
	T = SolarTherm.Utilities.CoolProp.stprops(propOut, prop1, p + time, prop2, h + 1e4*time, medium);
end CoolProp_example;
```
To run this model, you require to load the SolarTherm library to load the stprops.mo model. By running this example, the expected output in OMEdit should be the following:

[[https://github.com/solartherm/solartherm/blob/master/doc/img/stprops_example.png|alt=Screenshot]]
