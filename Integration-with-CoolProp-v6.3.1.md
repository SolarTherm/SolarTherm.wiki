# Ubuntu 16.04.6 LTS
Note: currently we are using the `stable` version of OpenModelica (i.e. '1.14.0-dev.01') until the version 1.14 `release` comes out. The following instructions were adapted from CoolProp's URL: http://www.coolprop.org/coolprop/wrappers/SharedLibrary/index.html#shared-library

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
By the time this instructions were written, CoolProp version was v6.3.1. SolarTherm uses an external C wrapper to call the shared library by using the external function stprops.mo. The C wrapper structure is as follows:
```
#include <stdio.h>
#include <stdlib.h>
#include <dlfcn.h>

double propsSI(const char *pOutput,const char *pInput1, double vInput1,const char *pInput2, double vInput2,const char *substance);

double propsSI(const char *pOutput,const char *pInput1, double vInput1,const char *pInput2, double vInput2,const char *substance){
	// Variable declaration
	double output;

	// load shared library; change this path as needed
	void *CoolPropDll;
	CoolPropDll = dlopen("libCoolProp.so", RTLD_LAZY);

	if (CoolPropDll != NULL) //If the library is loaded, get the function and run it
	{
		// Define library functions
		double (*PropsSIAddress)(const char* PropertyToReturn,const char* InputProperty1, double InputValue1,const char* InputProperty2, double InputValue2,const char* Refrigerant);
		PropsSIAddress = dlsym(CoolPropDll, "PropsSI");

		// call function
		output = PropsSIAddress(pOutput,pInput1,vInput1,pInput2,vInput2,substance);

		// unload library
		dlclose(CoolPropDll);
	}
	else{//If is not loaded, print an error
		printf("Could not load CoolProp.so.\n");
	}
	return output;
}
```