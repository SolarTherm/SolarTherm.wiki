At this point, the recommended Linux distribution for using SolarTherm is Ubuntu 18.04. We are working to check Ubuntu 20.04 support.

**Outdated -- our latest work in the 'master-m' branch has switched to the use of SCons for our build process, and works correctly now on both Linux (Ubuntu 18.04 and 20.04) and Windows (MSYS2). See the `.github/workflows/main.yml` and `.github/workflows/msys2.yml` files for some initial clues about this new process. We will be updating this documentation shortly.**

# Ubuntu 20.04.1 LTS

*In progress*. Ubuntu 20.04 makes use of Python3, so our instructions now make use of Python3 for the SolarTherm Python wrapper scripts.

```sh
for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` release"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
wget -q http://build.openmodelica.org/apt/openmodelica.asc -O- | sudo apt-key add - 
sudo apt update
sudo apt install openmodelica omlib-modelica-3.2.2
# install solartherm dependencies:
sudo apt-get install git cmake python3-scipy python3-matplotlib python3-pip
sudo pip3 install dymat pyswarm cma deap scoop
cd ~
git clone https://github.com/SolarTherm/SolarTherm.git solartherm
cd ~/solartherm
cmake -DCMAKE_INSTALL_PREFIX=~/.local && make -j4 install
```

Current issue: Python module installation does not complete. A manual tweak is needed. In `src/python/CMakeLists.txt`, make the following change:

```sh
#find_program(PYTHON "python")
find_program(PYTHON "python3")
```

After making this change, the final step completes successfully. The example problem using `SimpleSystem.mo` (details below) then works as intended. *HOWEVER*, there are still components of SolarTherm that currently depend on embedding Python2 functionality, which still need to be migrated before all aspects of SolarTherm can be used with Python3.

# Ubuntu 18.04.5 LTS

Open a terminal window and type the following. You will need 'root' privileges on the machine to be able to install the necessary packages.

```sh
# install openmodelica:
for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` release"; done | sudo tee /etc/apt
wget -q http://build.openmodelica.org/apt/openmodelica.asc -O- | sudo apt-key add - 
sudo apt update
sudo apt install openmodelica omlib-modelica-3.2.2
# install solartherm dependencies:
sudo apt-get install git cmake python-scipy python-matplotlib python-pip
sudo pip2 install dymat pyswarm cma pyevolve deap scoop
# install solartherm:
git clone https://github.com/SolarTherm/SolarTherm.git solartherm
cd solartherm
cmake -DCMAKE_INSTALL_PREFIX=~/.local -DFORCE_PYTHON_PREFIX=0 && make -j4 install
```

Everything is installed then in `~/.local` (the hidden folder `.local` within your home directory `~` -- use `ls -la ~` to see it)

To set up the environment variables so that you can run SolarTherm scripts, use `source ~/solartherm/src/env/st_local_env`. Having done that, you should be able to run:

```sh
cd ~/solartherm/examples
st_simulate SimpleSystem.mo
```

The key lines of output to check are (there will be other warnings and output, too):
```
index,epy (MWh/year),lcoe ($/MWh),capf (%),srev ($)
0,352.558326091,96.4900803985,40.246384257,16518.5840944
```
And you can make a plot of a few variables from the output file as follows (see below for expected output):
```sh
st_plotmat SimpleSystem_res_0.mat Q_flow_rec:wea.wbus.dni E P_elec 
```

# Ubuntu 16.04.6 LTS
Note: currently we are using the `release` version of OpenModelica (i.e. '1.14.2').

```sh
for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` release"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
#for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` stable"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
#for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` nightly"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
wget -q http://build.openmodelica.org/apt/openmodelica.asc -O- | sudo apt-key add - 
sudo apt update
# sudo apt install omlib-modelica-3.2.1 # use the earlier version if you experience difficulties with 3.2.2 or 3.2.3
# sudo apt install omlib-.* # other additional modelica libraries are optional
sudo apt install openmodelica omlib-modelica-3.2.2
```
Note, if you have any of the OpenModelica packages already installed on your system, it is recommended that you remove them before running the steps above. If SolarTherm is build against one version of OpenModelica, and then another version of OpenModelica is later installed, SolarTherm needs to be re-built.

Next, download the SolarTherm dependencies then download and build the SolarTherm code.

```sh
cd ~
sudo apt-get install git cmake python-scipy python-matplotlib python-pip
sudo pip2 install dymat pyswarm cma pyevolve deap scoop
git clone https://github.com/SolarTherm/SolarTherm.git solartherm
cd solartherm
cmake -DCMAKE_INSTALL_PREFIX=~/.local && make -j4 install
```
To quickly test that everything is running,

```sh
cd ~/solartherm/examples
. ../src/env/st_local_env
st_simulate SimpleSystem.mo
st_plotmat SimpleSystem_res_0.mat Q_flow_rec:wea.wbus.dni E P_elec 
```

This last command will open a window with which you can see the full year simulation. You can also zoom in and see different parts of the simulation.

[[https://github.com/solartherm/solartherm/blob/master/doc/img/simplesystem-plot.png|alt=Screenshot]]

And you can keep going with other simulations. If you want to remove the <env> variables without closing your terminal, you can run

```sh
st_deactivate
```

See the [Tutorial](http://solartherm.readthedocs.io/en/latest/tutorial.html) if you want to see more examples of what can be done with [the various 'st_' scripts](http://solartherm.readthedocs.io/en/latest/usage.html).

If you later want to update your code to use newer stuff from this git repository, 

```sh
cd ~/solartherm
git pull
cmake -DCMAKE_INSTALL_PREFIX=~/.local && make -j4 install
```