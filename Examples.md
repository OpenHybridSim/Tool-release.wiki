1. IEEE 9 Bus

 One line diagram of the IEEE 9 Bus system
![ieee 9 bus system](https://cloud.githubusercontent.com/assets/529196/5790498/1f01910c-9e59-11e4-9eb3-c8e9f2bb9c98.jpg)

In the following two test cases, only the bus 5 and the connected load are modeled in PSCAD as the detailed system, while the remainder of the system are represented as the external system.

Two PSCAD project files for the test cases and the IEEE 9 bus sytem data are provided along with the tool release, and they are available from https://github.com/OpenHybridSim/OHM-release/tree/master/Test%20cases

The data is of PSS/E V30 format.


1)CASE-1： Three-phase balanced application (only the positive sequence data is required) 
NOTE: This test case is corresponding to the PSCAD project file "IEEE9_bus5_positive.pscx".

step-1： import data and build positive sequence Thevenin equivalent for the external system
![import ieee9](https://cloud.githubusercontent.com/assets/529196/5790592/6a796926-9e5d-11e4-899c-184f313c7401.png)

Select the equivalent type, identify interface branches and  the side of the detailed system
![boundary config](https://cloud.githubusercontent.com/assets/529196/5790594/96c0440a-9e5d-11e4-9d95-aaf5e4e9ad73.png)

Build the external network equivalent through "simulation->build equivalent"
![build equivalent](https://cloud.githubusercontent.com/assets/529196/5790603/e2c15146-9e5d-11e4-8be1-e6703a2f4726.png) 

The equivalent data is output in a csv file:
![positive equivalent data](https://cloud.githubusercontent.com/assets/529196/5790625/0b7421da-9e5f-11e4-9179-f143e3cd07fe.png)
NOTE：The output Thevenin equivalent impedance(s) is in pu, need to be converted to an appropriate unit format for input in PSCAD

step-2: model the detailed system, including the external system equivalent, in PSCAD
 
![ieee9-bus5-positive](https://cloud.githubusercontent.com/assets/529196/5790585/17386f00-9e5d-11e4-9949-a830b9f7c7bb.png)

create the corresponding Thevenin voltage signals:
![thevenin voltage signal](https://cloud.githubusercontent.com/assets/529196/5790583/d885d43c-9e5c-11e4-85f1-eca24a1a3b5f.png)

step-3: run PSCAD simulation without fault and check the initialization result

step-4: create an instance of the PSCAD Socket component and configure the setting.
![socket component](https://cloud.githubusercontent.com/assets/529196/5790658/a6bfcd6e-9e60-11e4-8021-2dfc8470a9ea.png)

step-5: create the FFT component for extracting the sequence interface current injections using
![create FFT](https://cloud.githubusercontent.com/assets/529196/5790662/dc9301a4-9e60-11e4-9faa-0e0a2b68c6df.png)

step-6: start hybrid simulation on OpenHybridSim side and run EMT simulation immediately  

Simulation results of PSCAD:
![vth](https://cloud.githubusercontent.com/assets/529196/5790687/1e5f26e8-9e62-11e4-9e53-3f4e6caaa2ff.png)

![bus5_pos_positive_current injection](https://cloud.githubusercontent.com/assets/529196/5790698/718a041e-9e62-11e4-9a67-038370e2f1ff.png)

![bus5_pos_bus5 volt_rms](https://cloud.githubusercontent.com/assets/529196/5790700/8ee137f8-9e62-11e4-9960-4a532e44404e.png)

Output the TS simulation results:
![gen_output](https://cloud.githubusercontent.com/assets/529196/5790713/f5ebad70-9e62-11e4-9b69-22e8a6647057.png)

2)CASE-2： Single line to ground fault with three-phase/three-sequence network equivalents

The test case is corresponding to the PSCAD project file "IEEE9_bus5_3P.pscx" 
![ieee9-bus5-3P](https://cloud.githubusercontent.com/assets/529196/5790530/30d53842-9e5a-11e4-8607-49ce23acbf4a.png)


2. IEEE 39 Bus with a HVDC link
