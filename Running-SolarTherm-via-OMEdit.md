SolarTherm is working well with the OpenModelica tool `OMEdit`, a GUI-based tool for running Modelica simulations. There is not support for running financial calculations with OMEdit (those are so far implemented in Python as the `st` tools, see details [here](https://solartherm.readthedocs.io/en/latest/usage.html)), but a full annual performance simulation is possible.

It is suggested that you use the instructions for [[Building SolarTherm]] on Linux or [[Running SolarTherm on Windows (MSYS2)]] to get OMEdit. On Ubuntu systems, after the installation steps, OMEdit can be found by the Ubuntu system menu. On Windows systems, OMEdit is available after the installation of `OMEdit`.

Firstly you need to get the latest SolarTherm package by 

```sh
cd ~
git clone https://github.com/SolarTherm/SolarTherm.git solartherm
cd ~/solartherm
```

Then, open OMEdit and run it. When the GUI appears, select to open the SolarTherm 'package.mo' file (`~/solartherm/SolarTherm/package.mo`)

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-1.png|alt=omedit-1]]

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-2.png|alt=omedit-1]]

Then set the 'working directory' to the same location as above:

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-3.png|alt=omedit-1]]

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-4.png|alt=omedit-1]]

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-5.png|alt=omedit-1]]

Now, in the SolarTherm item in the left panel, open Examples→Solar Tower→SystemAnalysis_startup:

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-6.png|alt=omedit-1]]

The model file should open. You can click the little 'connections' icon above the source panel in order to view the model diagram:

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-flowsheet.png|alt=omedit-1]]

At this point you **should** just be able to click the 'solve' button to run the simulation with the default parameters:

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-7.png|alt=omedit-1]]

But we found that our current models require a little bit more configuration. Go to the solver configuration and choose the 'Simulation Flags' tab, then set the Non-Linear Solver to `newton`.

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-newton-solver-1.png|alt=omedit-1]]
[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-newton-solver-2.png|alt=omedit-1]]
[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-newton-solver-3.png|alt=omedit-1]]
[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-newton-solver-4.png|alt=omedit-1]]

Having set that, you can run the simluation:

[[https://github.com/SolarTherm/SolarTherm/blob/master/doc/img/omedit-newton-solver-6.png|alt=omedit-1]]

You will then be able to browse and plot calculation results.

Alternatively, you can run the `Reference_1` model via terminal by the following command:
```sh
st_simulate --np=0 --solver=dassl --nls=newton Reference_1.mo
```