1. Download the lib from https://github.com/OpenHybridSim/Tool-release/tree/master/PSCAD%20lib and import the pscad socket lib project (pscad_socket.pslx)into PSCAD workspace
![import pscad_socket lib](https://cloud.githubusercontent.com/assets/529196/5790302/d8540e1a-9e4e-11e4-9d01-9db8c95a5b2c.png)

2. Update the configuration of pscad_socket.pslx project by linking the downloaded static lib (pscad_socket.lib) to it. NOTE: the provided lib is only compatible with GFortran compiler
![link lib](https://cloud.githubusercontent.com/assets/529196/5790305/fc703508-9e4e-11e4-8808-00178c0201bc.png)

Some users experienced the following error after the successfully performing the configurations above. 

![image](https://cloud.githubusercontent.com/assets/529196/11431696/a3668b08-945a-11e5-886d-223d6eab65f1.png)

It is very likely that you directly downloaded it by double-clicking on the pscad_socket.lib file and saving it by "view raw". A quick solution to this issue is to download the whole project as a zip file. 

3. Create an instance of the socket component in your hybrid simulation project. If the PSCAD and OpenHybridSim are running in the same PC, use the IP Address: 127.0.0.1 
![create instance of socket component](https://cloud.githubusercontent.com/assets/529196/5790313/82b3ecea-9e4f-11e4-89b1-3ee7606104fd.png)
![socket component configuration](https://cloud.githubusercontent.com/assets/529196/5790398/600dd170-9e53-11e4-997e-db8fd72b1fb2.png)

4. Setting up the "start hybrid simulation" switching signal and the Thevenin equivalent source signals. 
_NOTE:The start hybrid simulation time threshold must be at least one TS simulation time step larger than the Time Delay value in the SOCKET COMPONENT setting to guarantee the updated Thevenin equivalent data is received before the voltage source signals are switched._
![hybrid simulation signal](https://cloud.githubusercontent.com/assets/529196/5790322/d18f8f40-9e4f-11e4-9dfa-a845f896374f.png)

5. FFT component for extracting the sequence based injection currents. Converting the magnitude to PU is required and phase output is in radian for this release.
![extracting seq current injections](https://cloud.githubusercontent.com/assets/529196/5790330/114751fe-9e50-11e4-874c-605cd6342415.png)
![FFT config](https://cloud.githubusercontent.com/assets/529196/5790354/d0f08506-9e51-11e4-9879-f0dc4c05323b.png)

6. Hybrid simulation configuration in OpenHybridSim
![hybrid simulation setting](https://cloud.githubusercontent.com/assets/529196/5790258/4be3b8dc-9e4d-11e4-9f3f-8dc3163fee8b.png)