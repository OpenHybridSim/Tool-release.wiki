1. IEEE 9 Bus

1) One line diagram of the IEEE 9 Bus system
![ieee 9 bus system](https://cloud.githubusercontent.com/assets/529196/5790498/1f01910c-9e59-11e4-9eb3-c8e9f2bb9c98.jpg)

In the following two test cases, only the bus 5 and the connected load are modeled in PSCAD as the detailed system, while the remainder of the system are represented as the external system.

Two PSCAD project files for the test cases and the IEEE 9 bus sytem data are provided along with the tool release, and they are available from https://github.com/OpenHybridSim/OHM-release/tree/master/Test%20cases

The data is of PSS/E V30 format.

2)Three-phase balanced application (only the positive sequence data is required) 
step-1： import data and build positive sequence Thevenin equivalent for the external system
![import ieee9](https://cloud.githubusercontent.com/assets/529196/5790592/6a796926-9e5d-11e4-899c-184f313c7401.png)

![boundary config](https://cloud.githubusercontent.com/assets/529196/5790594/96c0440a-9e5d-11e4-9d95-aaf5e4e9ad73.png)

![build equivalent](https://cloud.githubusercontent.com/assets/529196/5790603/e2c15146-9e5d-11e4-8be1-e6703a2f4726.png) 

![positive equivalent data](https://cloud.githubusercontent.com/assets/529196/5790612/547b6ad8-9e5e-11e4-90d7-855b50213663.png)
The output Thevenin equivalent impedance(s) is in pu, need to be converted to an appropriate unit format for input in PSCAD

step-2: model the detailed system, including the external system equivalent, in PSCAD
This test case is corresponding to the PSCAD project file "IEEE9_bus5_positive.pscx". 
![ieee9-bus5-positive](https://cloud.githubusercontent.com/assets/529196/5790585/17386f00-9e5d-11e4-9949-a830b9f7c7bb.png)

![thevenin voltage signal](https://cloud.githubusercontent.com/assets/529196/5790583/d885d43c-9e5c-11e4-85f1-eca24a1a3b5f.png)

step-3: run PSCAD simulation without fault and check the initialization result


step-4: 

3)Single line to ground fault with three-phase/three-sequence network equivalents

The test case is corresponding to the PSCAD project file "IEEE9_bus5_3P.pscx" 
![ieee9-bus5-3P](https://cloud.githubusercontent.com/assets/529196/5790530/30d53842-9e5a-11e4-8607-49ce23acbf4a.png)


2. IEEE 39 Bus with a HVDC link
