## Gain-Scheduled MPC Control of Nonlinear Chemical Reactor
**About the Continuous Stirred Tank Reactor**
<p>A continuously stirred tank reactor (CSTR) is a common chemical system in the process industry. A schematic of the CSTR system is:</p>

<p align="center"><img width="100%" src="https://github.com/robot-eng/MPC-matlab/blob/090f87319f1bdbf07e82b94e2664cd936d81adbe/image/image.png"></p>
<p>This system is a jacketed non-adiabatic tank reactor described extensively in [1]. The vessel is assumed to be perfectly mixed, and a single first-order exothermic and irreversible reaction, $A --> B$, takes place. The inlet stream of reagent A is fed to the tank at a constant volumetric rate. The product stream exits continuously at the same volumetric rate, and liquid density is constant. Thus, the volume of reacting liquid is constant.</p>

The inputs of the CSTR model are: 

$u_1=CA_i$ Concentration of $A$ in inlet feed stream $[kgmol/m^3]$

$u_2=T_i$ Inlet feed stream temperature $[K]$

$u_3=T_c$ Jacket coolant temperature $[K]$
        
The outputs of the model, which are also the model states, are: 

$y_1=x_1=CA$ Concentration of $A$ in reactor tank $[kgmol/m^3]$

$y_2=x_2=T$ Reactor temperature $[K]$  

- [Gain-Scheduled MPC Control of Nonlinear Chemical Reactor](</Gain-Scheduled MPC Control of Nonlinear Chemical Reactor/Gain-Scheduled MPC Control of Nonlinear Chemical Reactor.pdf>)
1. MPC single sim(mpc_mdl,10) / T=10
   
![alt text](https://github.com/robot-eng/MPC-matlab/blob/090f87319f1bdbf07e82b94e2664cd936d81adbe/image/10.png)

2. MPC single sim(mpc_mdl,60) / T= 60

![alt text](https://github.com/robot-eng/MPC-matlab/blob/090f87319f1bdbf07e82b94e2664cd936d81adbe/image/60.png)

3. MPC Multiple sim(mmpc_mdl), T=60

![alt text](https://github.com/robot-eng/MPC-matlab/blob/090f87319f1bdbf07e82b94e2664cd936d81adbe/image/MMPC.png)

<p>References: </p>
[1] Seborg, D. E., T. F. Edgar, and D. A. Mellichamp, Process Dynamics and Control, 2nd Edition, Wiley, 2004.