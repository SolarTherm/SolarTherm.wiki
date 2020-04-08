# Ubuntu 16.04.6 LTS
Note: currently we are using the `stable` version of OpenModelica (i.e. '1.14.0-dev.01') until the version 1.14 `release` comes out.

```sh
for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` stable"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
#for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` release"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
#for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` nightly"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
wget -q http://build.openmodelica.org/apt/openmodelica.asc -O- | sudo apt-key add - 
sudo apt update
# sudo apt install omlib-modelica-3.2.1 # use the earlier version if you experience difficulties with 3.2.2
# sudo apt install omlib-.* # other additional modelica libraries are optional
sudo apt install openmodelica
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