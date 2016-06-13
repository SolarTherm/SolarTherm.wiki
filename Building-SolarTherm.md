# Ubuntu 16.04

First install the OpenModelica environment (this assumes you want the 'release' branch; as of 11 Jun, this yields openmodelica 1.9.6 (`omc --version`) and omlib-modelica 3.2.1) -- I had some problems with the 'stable' branch when I tried):

    for deb in deb deb-src; do echo "$deb http://build.openmodelica.org/apt `lsb_release -cs` release"; done | sudo tee /etc/apt/sources.list.d/openmodelica.list
    wget -q http://build.openmodelica.org/apt/openmodelica.asc -O- | sudo apt-key add - 
    sudo apt-get update
    sudo apt-get install openmodelica
    sudo apt-get install omlib-.*

Next download SolarTherm dependencies then download and build the SolarTherm code:

    cd ~
    sudo apt-get install git cmake python-scipy python-matplotlib python-pip
    sudo pip2 install dymat pyswarm cma
    git clone https://github.com/SolarTherm/SolarTherm.git solartherm
    cd solartherm
    cmake -DCMAKE_INSTALL_PREFIX=~/.local && make -j4 install

To quickly test that everything is running,

    cd ~/solartherm/examples
    . ../src/env/st_local_env
    st_simulate SimpleSystem.mo
    st_plotmat SimpleSystem_res_0.mat Q_flow_rec:wea.wbus.dni E P_elec 

This last command will open a window with which you can see the full year simulation. You can also zoom in and see different parts of the simulation.

And you can keep going with other simulations. If you want to remove the <env> variables without closing your terminal, you can run

    st_deactiviate

See the [Tutorial](http://solartherm.readthedocs.io/en/latest/tutorial.html) if you want to see more examples of what can be done with the various 'st_' scripts.

If you later want to update your code to use newer stuff from this git repository, 

    cd ~/solartherm
    git pull
    cmake -DCMAKE_INSTALL_PREFIX=~/.local && make -j4 install
