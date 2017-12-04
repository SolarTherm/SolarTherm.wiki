****Note:**** Currently, there is a problem relating the compatibility of the OpenModelica compiler with Ubuntu 17.04 and Kubuntu 17.04, which needs to be resolved. As such, at the moment SolarTherm only works on Ubuntu 16.04.3 LTS 64 bit. In addition, users should use ` albterto-merge` branch in order to work with SolaTherm. This branch will be merged with the `master` branch soon.

The following presents how to run the example models available at SolarTherm. These examples include `SimpleSystem.mo`, `FuelSystem.mo`, `TroughWagner.mo`, `SolarFuelSystem.mo` and a few others. To run these models the `st_simulate` command should be used, which in essence compiles the respective model, compiles the simulation and finally runs the simulation through the OpenModelica platform. 

Here is the instruction to run the foregoing (e.g. `SimpleSystem.mo`):
```sh	
cd ~/.local/lib/omlibrary/
rm -rf SolarTherm/
cd ~/solartherm/
git checkout alberto-merge
cmake -DCMAKE_INSTALL_PREFIX=~/.local && make -j4 install
cd examples/
. ../src/env/st_local_env
st_simulate SimpleSystem.mo
```
In order to optimise the performance of this model (i.e. minimising the levelised cost of electricity LCOE)), the ` st_optimise` command should be used as follows:
```sh	
st_optimise -v SimpleSystem.mo P_name=50000,150000,100000 t_storage=1,24,1
```
This way, the optimal value of LCOE for the given range of design variables (i.e. the nominal capacity of the power block (P_name) and the storage tank hours (t_storage)) can be obtained.

To run solar fuel models, the `--fuel` flag is required when using the `st_simulate` and `st_optimise` commands as follows:

```sh	
st_simulate --fuel SolarFuelSystem.mo 

st_optimise -v --fuel --objective=lcof SolarFuelSystem.mo t_storage=1,24,1

```
In addition to optimising minimisation problems (e.g. minimising LCOE or LCOF), our optimisation script is also capable of handling maximisation (e.g. maximising annaul energy production or capacity factor) as well as multi-objective optimisation problems. To use these features, the `--framework` flag is needed to specify which optimisation framework should be used (i.e. `soo_min`, `soo_max`, or `moo`, which indicate single-objective minimisation, ingle-objective maximisation and multi-objective optimisation frameworks respectively). For the multi-objective optimisation problems, the `--method` flag must be `nsga2` in order to use the Non Sorting Genetic Algorithm II to conduct the optimisation. As a case in point, the following command runs a multi-objective optimisation of the `SimpleSystem.mo` model:
```sh	
st_optimise -v --objective=lcoe,epy --framework=moo --method=nsga2 SimpleSystem.mo P_name=50000,150000,100000 t_storage=3,15,5
```
The following plot should appear at the end of the optimisation, showing the Pareto front of the selected objectives:
[[https://github.com/solartherm/solartherm/blob/alberto-merge/doc/img/ParetoFront_SimpleSystem.png|alt=Screenshot]]

Please note that the current version of ` Reference_1.mo` and ` Reference_1_fluid.mo` models cannot be run through terminal at the moment, and modifications will be made soon to resolve this.
