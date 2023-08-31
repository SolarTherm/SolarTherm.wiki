This tutorial involves using a simple energy balance model of a concentrated solar power (CSP) system in SolarTherm to evaluate its annual energy production and levelised cost of electricity. This was originally developed by Armando Fontalvo, Ye Wang and John Pye in Oct 2020 for  an undergraduate course called [Solar Thermal Technologies](https://programsandcourses.anu.edu.au/course/engn4525) at the Australian National University (ANU). The following sections are included in this tutorial:

1. A brief introduction of concentrated solar power (CSP) system
2. A brief introduction of SolarTherm and OpenModelica
3. CSP system modelling example using SolarTherm

      3.1. Parameters

      3.2. Variables

      3.3. Component modelling

      3.4. System cost

      3.5. LCOE

      3.6. Running the case from a command line

4. Questions to think 

# 1. Introduction

A CSP tower system consists of a heliostat field, tower and receiver, power block, and optional storage. The field of heliostats focus direct normal solar radiation onto the receiver at the top of the tower, where a heat-transfer fluid (HTF) is heated and pumped to the power block where the thermal energy is converted to electricity. In this tutorial, the `SimpleSystem` model within SolarTherm will be used to simulate a CSP system (See the figure below, source from https://www.energy.gov) to estimate its performance and revenue by considering the solar resource and meteorological conditions of Mildura (Australia).

[[https://github.com/solartherm/solartherm/blob/master/doc/img/tutorial-csp-system.png|alt=screenshot]]


# 2. SolarTherm and OpenModelica

SolarTherm is a computational tool that encompasses a variety of solar thermal-related component models built on OpenModelica. [Modelica](https://en.wikipedia.org/wiki/Modelica) is an object-oriented modelling language that models systems by using differential-algebraic equation systems (DAEs), and discrete events. SolarTherm uses the Modelica standard libraries (MSL), and also groups the models into categories for source input, collectors, receivers, storage, power blocks, fluid properties, control and finances. SolarTherm users can create or modify models, edit connections, simulate models, and plot results using a graphical user interface such as OMEdit (see Figure below), or by editing the model files and running the simulation from the command line on Windows or Linux.


[[https://github.com/solartherm/solartherm/blob/master/doc/img/tutorial-omedit.png|alt=screenshot]]


Additionally, SolarTherm includes a set of Python subroutines (called `st` tools) designed for data preparation, simulation execution, and post-simulation result processing. The SolarTherm package parameterises the size and cost of components, and also estimate the revenue of a power plant based on external user-defined electricity price data. Besides, the Levelised Cost of Electricity (LCOE) is processed by the Python subroutines.

* `st_simulate`: a python script for simulating a plant model. It compiles the model, calls the simulation, and post processes the results. It can also be used for performing parameter sweeps or just changing individual parameters without having to recompile the model each time.

* `st_optimise`: a python script for optimising model parameters according to some cost. Currently this supports the unconstrained methods provided in the scipy library.

* `st_plotmat`: a python script for easily plotting the results from a simulation. Behind the scenes it uses the common matplotlib library.

* `st_wea_to_mo`: a python script for converting TMY3 weather data into a format that is suitable for import into a simulation table.

* `st_inspect`: a python script for converting simulation results into CSV data. Results are output to the console (standard output) but can also be directed into a file (e.g. `st_inspect myfile.res>output.csv` ).


You can learn more about the above-mentioned commands by typing one  command with '-h'. It shows the corresponding user manual. For example:

```sh
st_simulate -h
```
## 2.1 Installation

To install and run SolarTherm from command lines, 

* for Linux systems, please follow the instructions from [Building SolarTherm on Ubuntu](https://github.com/SolarTherm/SolarTherm/wiki/Building-SolarTherm), 
* for Windows systems, please follow the instructions from the [Building SolarTherm on Windows](https://github.com/SolarTherm/SolarTherm/wiki/Running-SolarTherm-on-Windows-%28MSYS2%29).

## 2.2 Running SolarTherm examples

To run SolarTherm examples from command lines, follow the steps shown [here](https://github.com/SolarTherm/SolarTherm/wiki/Running-SolarTherm-examples).

Alternative, you can run SolarTherm examples via OMEdit following the instructions from [here](https://github.com/SolarTherm/SolarTherm/wiki/Running-SolarTherm-via-OMEdit).

# 3. CSP system-modelling example using SolarTherm

For this tutorial, you will use a simplified CSP system model, called `SimpleSystem`, which you can find in the SolarTherm examples folder. To access the source code of this example, you can open the text file `SimpleSystem.mo` by using your preferred text editor or OMEdit.

The `SimpleSystem` models the heliostats field, the receiver, the power cycle, and the storage (see Figure below), while integrates the operation of intermediate devices, such as pumps and controllers, to the energy balances of the main components.


[[https://github.com/solartherm/solartherm/blob/master/doc/img/tutorial-simplesystem.png|alt=screenshot]]


The `SimpleSystem` uses a Modelica class called "model". This class allows declaring parameters and variables, importing other model classes, making assignments through algorithms, and specifying the algebraic differential equations (ADE) that model the dynamic behaviour of the components.

\subsection{Parameters}
The parameters are user-defined variables to size the system and define its nominal ratings, the trips for the control, the schedule of the power block operation, and the capital and maintenance costs of the system. For this tutorial, you will focus on the following design parameters:

\begin{itemize}
\item The \texttt{A\_con} parameter defines the total field area. The field area can be calculated as:
\begin{equation}
A_\mathrm{con} = n_\mathrm{heliostats}\cdot A_\mathrm{heliostat}
\label{area_con}
\end{equation}
where $n_\mathrm{heliostats}$ is the number of heliostats and $A_\mathrm{heliostat}$ is the heliostat aperture area.
\item The \texttt{A\_rec} parameter defines the area that absorbs the concentrated solar radiation from the heliostats field.
\item The \texttt{P\_name} parameter defines the power output of the turbine at nominal operation.
\item The \texttt{t\_storage} parameter defines the time, in hours, that the turbine can operate at nominal conditions when the field is off. This parameters also defines the maximum capacity of the thermal energy storage.
\item The \texttt{eff\_rec} and \texttt{eff\_blk} parameters define the energy conversion efficiencies of the receiver and the power block. By increasing these parameters you can boost the annual energy output of the plant.
\end{itemize}

This how these parameters are defined within the \texttt{SimpleSystem}:
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
{\footnotesize\texttt{%
\parameter SI.Area A\_con = 700 \textcolor{comments}{"Area of concentrator"};\\
\parameter SI.Area A\_rec = 1 \textcolor{comments}{"Area of receiver aperture"};\\
\parameter Real C = 0.65*A\_con/A\_rec \textcolor{comments}{"Concentration ratio"};\\
\parameter SI.Efficiency eff\_rec = 0.9 \textcolor{comments}{"Receiver efficiency"};\\
\parameter SI.Efficiency eff\_blk = 0.48 \textcolor{comments}{"Power block efficiency"};\\
\parameter SI.Power P\_name = 100000 \textcolor{comments}{"Power block nominal power"};\\
\parameter Real t\_storage(unit="hour") = 5 \textcolor{comments}{"Hours of storage"};\\
\parameter SI.Energy E\_max = P\_name*t\_storage*3600/eff\_blk \textcolor{comments}{"Max stored energy"};
}}\par
\end{tcolorbox}

As you will see in section \ref{example}, these parameters can be updated from the command line without access the source code.

\subsection{Variables}
The time-dependent variables are the product of solving the model at each time step and represent the ourput of the simulation. For this tutorial you will focus on the following variables:\par
\begin{itemize}
\item \texttt{Q\_flow\_rec}: the receiver input, which is also the field output.
\item \texttt{Q\_flow\_chg}: the receiver output, which is the energy input of the thermal energy storage.
\item \texttt{Q\_flow\_dis}: the heat input to the run the power block.
\item \texttt{P\_elec}: the net power output to the grid.
\item \texttt{R\_spot}: the accumulated revenue of the system at each time step.
\item \texttt{E\_elec}: the accumulated energy output of the system at each time step.
\item \texttt{E}: the energy stored at the tanks at each time step.
\end{itemize}

This how these variables are defined within the \texttt{SimpleSystem}:
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
{\footnotesize\texttt{%
SI.HeatFlowRate Q\_flow\_rec \textcolor{comments}{"Heat flow into receiver"};\\
SI.HeatFlowRate Q\_flow\_chg \textcolor{comments}{"Heat flow into tank"};\\
SI.HeatFlowRate Q\_flow\_dis \textcolor{comments}{"Heat flow out of tank"};\\
SI.Power P\_elec \textcolor{comments}{"Output power of power block"};\\
SI.Energy E(min=0, max=E\_max) \textcolor{comments}{"Stored energy"};\\
SI.HeatFlowRate Q\_flow\_sched \textcolor{comments}{"Discharge schedule"};\\
SolarTherm.Utilities.Finances.Money R\_spot(start=0, fixed=true) \textcolor{comments}{"Spot market revenue"};\\
SI.Energy E\_elec(start=0, fixed=true) \textcolor{comments}{"Generate electricity"};
}}\par
\end{tcolorbox}


\subsection{Component modelling}
\subsubsection{Sun}
The \texttt{SimpleSystem} considers only the direct normal irradiance ($I_\mathrm{dni}$), which is obtained from a Typical Meteorological Year (TMY3) file for the location of Mildura (Australia). SolarTherm reads the TMY3 file and interpolates $I_\mathrm{dni}$ as a function of time.

This is how SolarTherm reads the TMY3 file and creates the object \texttt{wea} to interpolate the direct normal irradiance:
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\begin{Verbatim}[showspaces=false,fontsize=\footnotesize, commandchars=\\\{\}]
\parameter \textcolor{red}{String} wea\_file = Modelica.Utilities.Files.loadResource(
                   "modelica://SolarTherm/Data/Weather/Mildura\_Real2010\_Created20130430.motab");

\ldots

SolarTherm.Models.Sources.Weather.WeatherSource wea(file=wea_file);
\end{Verbatim}
\end{tcolorbox}

\subsubsection{Heliostat field}
The model assumes a contant optical efficiency, but calculates the receiver input depending on the available DNI and the available storage capacity. From Figure \ref{state_con} the system shuts-down the field when DNI is too low to operate, and starts-up the field until when the DNI is high enough to operate. Figure \ref{state_con} also shows that the system operates the power block directly from the receiver when the storage is full.

Based on the operation modes in Figure \ref{state_con}, the system calculates the receiver input as:
\begin{equation}
\dot{Q}_\mathrm{flow,rec} = 
	\begin{cases} 
	0 & \text{no sun, field is off}\\
	f_\mathrm{ramp,con} C A_\mathrm{rec} I_\mathrm{dni} & \text{field start-up or shut-down}\\
	\min\{C A_\mathrm{rec} I_\mathrm{dni},\,\dot{Q}_\mathrm{flow,dis}/\eta_\mathrm{blk}\} & \text{storage is full}\\
	C A_\mathrm{rec} I_\mathrm{dni} & \text{full load operation}
	\end{cases}
\end{equation}

This how the heliostats field model is defined within the \texttt{SimpleSystem}:
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\begin{Verbatim}[showspaces=false,fontsize=\footnotesize, commandchars=\\\{\}]
\If con\_state <= 1 \Then
    Q\_flow\_rec = 0;
    fr\_dfc = 0;
\Elseif con\_state == 2 \Then
    Q\_flow\_rec = fr\_ramp\_con * max(C*wea.wbus.dni*A\_rec, 0);
    fr\_dfc = \If ramp\_order == 0 \Then 0 else 1;
\Elseif con\_state == 5 \Then
    Q\_flow\_rec = fr\_ramp\_con * max(C*wea.wbus.dni*A\_rec, 0);
    fr\_dfc = \If ramp\_order == 0 \Then 0 else 1;
\Else
    \If full \Then
        \If eff\_rec*(C*wea.wbus.dni*A\_rec) > Q\_flow\_dis \Then
            Q\_flow\_rec = min(Q\_flow\_dis/eff\_rec, max(C*wea.wbus.dni*A\_rec, 0));
            fr\_dfc = Q\_flow\_dis / (max(C*wea.wbus.dni*A\_rec, 0) + 1e-10);
        \Else
            Q\_flow\_rec = max(C*wea.wbus.dni*A\_rec, 0);
            fr\_dfc = 1;
        \Endif;
    \Else
        Q\_flow\_rec = max(C*wea.wbus.dni*A\_rec, 0);
        fr\_dfc = 1;
    \Endif;
\Endif;
\end{Verbatim}
\end{tcolorbox}

\begin{figure}[!ht]
	\centering
	\includegraphics[width=0.75\textwidth]{figs/state_con.png}
	\caption{The state diagram for the concentrator.}
	\label{state_con}
\end{figure}

\subsubsection{Receiver}
The receiver output is calculated assuming a constant thermal efficiency:

\begin{equation}\label{storage_input}
	\dot{Q}_\mathrm{flow,chg} = \eta_\mathrm{rec}\dot{Q}_\mathrm{flow,rec}
\end{equation}

This how the receiver model is defined within the \texttt{SimpleSystem}:
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\begin{Verbatim}[showspaces=false,fontsize=\footnotesize, commandchars=\\\{\}]
Q_flow_chg = eff_rec*Q_flow_rec;
\end{Verbatim}
\end{tcolorbox}

\subsubsection{Energy storage and power block}
Energy storage is explicitly modelled only in the tanks, since the controlled dynamics of the receiver and power block is much faster. The energy accumulated in the storage is calculated based on the energy balance in Eq. (\ref{storage}):
\begin{equation}\label{storage}
\frac{dE}{dt} = \dot{Q}_\mathrm{flow,chg} - \dot{Q}_\mathrm{flow,dis}
\end{equation}
where the energy input and output is determined from Eqs. (\ref{storage_input}) and (\ref{storage_output}) depending on the concentrator and power block operation modes. 

\begin{figure}[!ht]
	\centering
	\includegraphics[width=0.75\textwidth]{figs/state_blk.png}
	\caption{The state diagram for the power block.}
	\label{state_blk}
\end{figure}

From Figure \ref{state_blk}, the system shuts-down the power block when the storage is empty or there is no demand from the grid. Then it starts-up the power block when the storage is available and the demand is above zero. 

\begin{equation}\label{storage_output}
\dot{Q}_\mathrm{dis} = 
	\begin{cases} 
	0 & \text{storage is empty or no power demand}\\
	f_\mathrm{ramp,blk}\dot{Q}_\mathrm{sch} & \text{power block start-up or shut-down}\\
	\dot{Q}_\mathrm{sch} & \text{full load operation}
	\end{cases}
\end{equation}
The \texttt{SimpleSystem} simulates the power block operation assuming a constant power block efficiency ($\eta_\mathrm{blk}$).
\begin{equation}
P_\mathrm{elec} = \eta_\mathrm{blk}\dot{Q}_\mathrm{dis}
\end{equation}

This how the storage and power block models are defined within the \texttt{SimpleSystem}:
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\begin{Verbatim}[showspaces=false,fontsize=\footnotesize, commandchars=\\\{\}]
\textcolor{keyword}{der}(E) = Q_flow_chg - Q_flow_dis;

\ldots

\If blk_state <=1 \Then
    Q_flow_dis = 0;
    P_elec = 0;
\Elseif blk_state == 2 \Then
    Q_flow_dis = \If ramp_order == 0 \Then Q_flow_sched \Else fr_ramp_blk * Q_flow_sched;
    P_elec = eff_blk*Q_flow_dis;
\Elseif blk_state == 4 \Then
    Q_flow_dis = fr_ramp_blk * Q_flow_sched;
    P_elec = eff_blk*Q_flow_dis;
\Else
    Q_flow_dis = Q_flow_sched;
    P_elec = eff_blk*Q_flow_dis;
\Endif;
\end{Verbatim}
\end{tcolorbox}

\subsection{System cost}
The \texttt{SimpleSystem} calculates the system cost from the following costing categories:
\begin{itemize}
\item Field cost: The cost basis is 120 USD per m\textsuperscript{2} of mirror area. Therefore
\begin{equation}
C_\mathrm{field} = 120\cdot A_\mathrm{col,m\textsuperscript{2}}
\end{equation}
\item Receiver cost: The receiver cost is calculated from the concentration ratio and the receiver area:
\begin{equation}
C_\mathrm{rec} = 135\cdot C\cdot A_\mathrm{rec,m\textsuperscript{2}}
\end{equation}
where the concentration ratio is:
\begin{equation}
C = 0.65\cdot A_\mathrm{col}/A_\mathrm{rec}
\end{equation}
\item Storage cost: The cost basis is 30 USD per MWh of storage capacity. Then:
\begin{equation}
C_\mathrm{storage} = 30\cdot E_\mathrm{max,MWh}
\end{equation}
\item Power block cost: The cost basis is 1440 USD per kWe of power block nominal power.
\begin{equation}
C_\mathrm{block} = 1440\cdot P_\mathrm{name,kWe}
\end{equation}
\end{itemize}


\subsection{LCOE}\label{lcoe}

The levelised cost of electricity (LCOE) is calculated according to Eq.(\ref{eq:lcoe}),

\begin{equation}\label{eq:lcoe}
LCOE= \frac{
	\sum_{i=0}^{i=t_\mathrm{cons}-1} \frac{C_\mathrm{tot}}{t_\mathrm{cons}(1+r)^i}+\sum_{i=1}^{i=t_\mathrm{life}} \frac{C_\mathrm{OM}}{(1+r)^i}} {\sum_{i=1}^{i=t_\mathrm{life}}\frac{E}{(1+r)^i}}
\end{equation}

where $C_\mathrm{tot}$ is the total capital cost, $C_\mathrm{OM}$ is the operations and maintenance (O\&M) cost, $E$ is the energy produced per year, $r$ is the real discounted rate, $t_\mathrm{cons}$ is the construction time and $t_\mathrm{life}$ is the total life time of the plant.

We take the convention that payments made or energy produced during a year are discounted at the end of that year. For example, in the O\&M
costs, the payment of the first year has a present value of $C_\mathrm{OM}/(1 + r)$. This will tend to underestimate costs but also underestimate the value of the energy produced. The effect will tend to be cancelled out, but it will remain a difference between LCOE calculated using the start of the year. The capital costs are discounted at the start of the year instead, and are split over each year of construction. 


\subsection{Running the case from the command line}\label{example}
\begin{enumerate}
\item Open a new terminal window to run SolarTherm and type the following command to access the examples folder:\par

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{cd $\sim$/solartherm/examples/}\par
\end{tcolorbox}

\item Then, run the following command to set up the correct environment variables for the command line to find SolarTherm:\par

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{. ../src/env/st\_local\_env}\par
\end{tcolorbox}

\item Finally, run the \texttt{st\_simulate} command to compile the \texttt{SimpleSystem} model, call the simulation, and post processes the results:\par

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{st\_simulate SimpleSystem.mo}
\end{tcolorbox}

You should obtain the following results:

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{index,epy (MWh/year),lcoe (\$/MWh),capf (\%),srev (\$)\\
0, 352.558326091, 96.4900803985, 40.246384257, 16518.5840944
}
\end{tcolorbox}

You should read these results as follows:
\begin{itemize}
\item index: 0
\item Annual energy output (epy): 352.558326091 MWh/year
\item Levelised cost of energy -- LCOE (lcoe): 96.4900803985 USD/MWh
\item Capacity factor (capf): 40.246384257 \%
\item Revenue (srev): 16518.5840944 USD
\end{itemize}

\item Run the \texttt{st\_plotmat} command to plot the following variables by using the python matplotlib library\footnote{https://matplotlib.org/}:  $\dot{Q}_\mathrm{flow,rec}$, $I_\mathrm{dni}$, $E$ and $P_\mathrm{elec}$

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{st\_plotmat SimpleSystem\_res\_0.mat Q\_flow\_rec:wea.wbus.dni E P\_elec}\par
\end{tcolorbox}

\item This last command will open a window with which the user can see the full year simulation. The user can also zoom in and see different parts of the simulation (Figure \ref{st_plotmat}).

\begin{figure}[!ht]
\centering
\includegraphics[width=0.8\textwidth]{figs/st_plotmat.png}
\caption{Full year simulation results for the default values the \texttt{SimpleSystem.mo}}
\label{st_plotmat}
\end{figure}

\item To plot the results for a limited number of days, you can use the \texttt{--xlim} option from the \texttt{st\_plotmat} command. As an example type the following instruction to plot the variables $\dot{Q}_\mathrm{flow,chg}$, $I_\mathrm{dni}$, $E$ and $P_\mathrm{elec}$ for the first 2 days of the year.

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{\small st\_plotmat -{}-xlim 0d 2d SimpleSystem\_res\_0.mat wea.wbus.dni:P\_elec,Q\_flow\_chg E}
\end{tcolorbox}

\begin{figure}[!ht]
\centering
\includegraphics[width=0.8\textwidth]{figs/st_plotmat_2days.png}
\caption{2 days simulation results for the default values the \texttt{SimpleSystem.mo}}
\label{st_plotmat-2days}
\end{figure}

You will obtain the plots from Figure \ref{st_plotmat-2days}. From this Figure, on day 1 the receiver output ($\dot{Q}_\mathrm{flow,chg}$) follows the DNI profile, charging the storage and allowing the power block to run a few hours after sunset. However, on day 2 the DNI is higher than on day 1, increasing the receiver output. This causes the tank to fill up and the receiver output must be reduced in the afternoon. As a result, the stored energy is enough to run the power block a few hours more than on day 1.

\item \texttt{st\_simulate} can be used to run parametric sweeps. To sweep a parameter like the full load hours of storage (\texttt{t\_storage}), a single command can be typed on the command line, obtaining the curves from Figure \ref{lcoe_vs_tstorage}:\label{10}
		
\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{st\_simulate -{}-plot capf,epy,lcoe SimpleSystem.mo t\_storage=5,6,7}
\end{tcolorbox}
		
\begin{figure}[!ht]
\centering
\includegraphics[width=0.8\textwidth]{figs/lcoe_vs_tstorage.png}
\caption{The effect of \texttt{t\_storage} on the (a) LCOE, (b) Capacity Factor and (c) Energy Per Year.}
\label{lcoe_vs_tstorage}
\end{figure}

\item To plot the dynamic results for one specific case in step \ref{10}, you can use the \texttt{st\_plotmat} command and the \textit{index} of the result file (\texttt{SimpleSystem\_res\_*.mat}): The \texttt{*} is 0 for the first case (\texttt{t\_storage=5}), 1 for the second case (\texttt{t\_storage=6}), and 2 for the third case (\texttt{t\_storage=7}).

\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]
\texttt{\small st\_plotmat -{}-xlim 0d 2d SimpleSystem\_res\_0.mat wea.wbus.dni:P\_elec,Q\_flow\_chg E}
\texttt{\small st\_plotmat -{}-xlim 0d 2d SimpleSystem\_res\_1.mat wea.wbus.dni:P\_elec,Q\_flow\_chg E}
\texttt{\small st\_plotmat -{}-xlim 0d 2d SimpleSystem\_res\_2.mat wea.wbus.dni:P\_elec,Q\_flow\_chg E}
\end{tcolorbox}

From Figure \ref{7h} you can see that the 7-hour case produces more energy because it has a higher storage capacity and does not get full as quickly as the 6-hour and 5-hour cases.
\begin{figure}[!ht]
\centering
\includegraphics[width=0.7\textwidth]{figs/example_5h}
\caption{2 days simulation results for 5 hours of storage}
\label{5h}
\end{figure}

\begin{figure}[!ht]
\centering
\includegraphics[width=0.7\textwidth]{figs/example_6h}
\caption{2 days simulation results for 6 hours of storage}
\label{6h}
\end{figure}

\begin{figure}[!ht]
\centering
\includegraphics[width=0.7\textwidth]{figs/example_7h}
\caption{2 days simulation results for 7 hours of storage}
\label{7h}
\end{figure}

\end{enumerate}

\section{Problems}
Figure \ref{two-tank-tower} shows the schematic diagram of a two-tank CSP plant using solar salt as the heat transfer fluid and storage medium. Table \ref{configuration-1} presents the default parameters of a 110 MW\textsubscript{e} of such kind CSP plant located in Mildura (Australia). 

\begin{figure}[h!]
	\centering
	\includegraphics[width=1.0\textwidth]{figs/exam04.png} 
	\caption{Solar thermal power plant. Source: NREL System Advisor Model.}
	\label{two-tank-tower}
\end{figure}

\begin{table}[!h]
\centering
\caption{Configuration of the CSP plant for problems 1-3.}
\begin{tabular}{ll}
\hline
Parameter & Value \\ \hline
Project name & ENGN4525\\
Power block nominal power (W) & 110e6\\
Hours of storage & 17.5\\
Number of heliostats & 10,600\\
Heliostat aperture area (m\textsuperscript{2}) & 140\\
\hline
\end{tabular}
\label{configuration-1}
\end{table}

\begin{enumerate}

\item By using the \texttt{SimpleSystem} model and the data from Table \ref{configuration-1}, determine the annual energy output, the capacity factor, and the LCOE of the CSP plant assuming a receiver efficiency of 80\% and a power block efficiency of 43\%. \textbf{(5 marks)}\label{1}

\item From the answer of question \ref{1}, plot the results for the summer and winter solstice (i.e.\ 21 Dec and 21 Jun) and compare the behaviour of DNI ($I_\mathrm{dni}$), receiver output ($\dot{Q}_\mathrm{flow,chg}$), stored energy ($E$), and electricity output ($P_\mathrm{elec}$) between the these two days. \textbf{(10 marks)}.

\item Use the \texttt{SimpleSystem} to simulate the CSP plant in Table \ref{configuration-1} but considering the following hours of storage: 8 h, 12 h, 16h and 18h. 
\begin{enumerate}
\item Plot and identify the trend in the annual energy output and the capacity factor when the storage hours are increased. \textbf{(5 marks)}\label{4a}

\item Based on the behaviour of DNI ($I_\mathrm{dni}$), receiver output ($\dot{Q}_\mathrm{flow,chg}$), stored energy ($E$), and electricity output ($P_\mathrm{elec}$) for one week in summer and one week in winter, justify the trend from question \ref{4a}. \textbf{(7.5 marks)}

\item Plot and identify the trend in LCOE. Based on this trend, is it better to design CSP plants for low-capacity storage or high capacity storage? Justify your answer. \textbf{(7.5 marks)}
\end{enumerate}

\item Use the \texttt{SimpleSystem} to simulate the CSP plant in Table \ref{configuration-1} but considering the following number of heliostats: 7000, 9000, 11000. \textbf{Hint:} Use the equation \ref{area_con} to calculate the field area parameter (\texttt{A\_con}).
\begin{enumerate}
\item Plot and identify the trend in the annual energy output and the capacity factor when the area of collector (field area) is increased. \textbf{(5 marks)}\label{5a}

\item Based on the behaviour of DNI ($I_\mathrm{dni}$), receiver output ($\dot{Q}_\mathrm{flow,chg}$), stored energy ($E$), and electricity output ($P_\mathrm{elec}$) for one week in summer and one week in winter, justify the trend from question \ref{5a}. \textbf{(7.5 marks)}

\item Plot and identify the trend in LCOE. Based on this trend, is it better to design CSP plants with smaller or larger fields? Is it reasonable to make this decision based on a constant optical efficiency? Justify your answer. \textbf{(7.5 marks)}
\end{enumerate}

\item Use the \texttt{SimpleSystem} to simulate the CSP plant in Table \ref{configuration-1} but considering the following receiver efficiencies: 70\%, 80\% and 90\%.
\begin{enumerate}
\item Plot and identify the trend in the annual energy output and the capacity factor when the receiver efficiency is increased. \textbf{(5 marks)}\label{6a}

\item Based on the behaviour of DNI ($I_\mathrm{dni}$), receiver output ($\dot{Q}_\mathrm{flow,chg}$), stored energy ($E$), and electricity output ($P_\mathrm{elec}$) for one week in summer and one week in winter, justify the trend from question \ref{6a}. \textbf{(7.5 marks)}

\item Plot and identify the trend in LCOE. Is it reasonable to select the high-efficiency receiver under the assumptions of the \texttt{SimpleSystem}? Justify your answer. \textbf{(7.5 marks)}
\end{enumerate}

\item By using the \texttt{SimpleSystem} and the parameters from Table \ref{configuration-1}, find the optimum hours of storage and number of heliostats that minimises LCOE. \textbf{(20 marks)}
\end{enumerate}

\section{Extension Questions (Completely Optional)}

\begin{enumerate}
	\item How does the \texttt{SimpleSystem} model work and how does Modelica solve equations? More to check here:
	\begin{tcolorbox}[colback=black!5!white,colframe=black!75!black]

	\begin{enumerate}

		\item {SolarTherm Documentation: \small\texttt{https://solartherm.readthedocs.io/en/latest/}}\par

		\item Modelica Models, Examples and Libraries: {\small\texttt{https://is.gd/JTUeV4}}

	\end{enumerate}

		
	\end{tcolorbox} 
	
	\item Consider about the receiver model. Instead of using a constant receiver efficiency, how to physically evaluate the receiver efficiency with surface temperature, emissivity, external heat transfer coefficient and ambient temperature that provided in the weather file?  
	
	\item The optical efficiency of the heliostat field is affected by sun positions, but was assumed as a constant in the \texttt{SimpleSystem} model. How to implement the field efficiency as a result that depends on sun positions? (Hint: see \texttt{Reference\_2.mo} in the examples folder)
	
	\item How much backup fuels can be saved by applying the energy storage system in the configuration of the CSP plant that was defined in Table\ref{configuration-1}?




