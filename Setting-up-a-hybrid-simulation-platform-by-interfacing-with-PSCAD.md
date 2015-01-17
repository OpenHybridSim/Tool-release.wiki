1. Import the pscad socket lib into PSCAD workspace
![import pscad_socket lib](https://cloud.githubusercontent.com/assets/529196/5790302/d8540e1a-9e4e-11e4-9d01-9db8c95a5b2c.png)

2. Link the static lib. Please note that the provided lib is only compatible with the GFortran compiler

![link lib](https://cloud.githubusercontent.com/assets/529196/5790305/fc703508-9e4e-11e4-8808-00178c0201bc.png)

3. Create an instance of the socket component in your hybrid simulation project
![create instance of socket component](https://cloud.githubusercontent.com/assets/529196/5790313/82b3ecea-9e4f-11e4-89b1-3ee7606104fd.png)

![socket component configuration](https://cloud.githubusercontent.com/assets/529196/5790398/600dd170-9e53-11e4-997e-db8fd72b1fb2.png)

4. Setting up the "start hybrid simulation" switching signal and the Thevenin equivalent source signals
![hybrid simulation signal](https://cloud.githubusercontent.com/assets/529196/5790322/d18f8f40-9e4f-11e4-9dfa-a845f896374f.png)

_NOTE:the start hybrid simulation time threshold must be at least one TS simulation time step larger than the Time Delay value in the SOCKET COMPONENT setting to guarantee the updated Thevenin equivalent data is received before the voltage source signals are switched._

5. FFT component for extracting the sequence based injection currents. Converting the magnitude to PU is required and phase output is in radian for this release.

![extracting seq current injections](https://cloud.githubusercontent.com/assets/529196/5790330/114751fe-9e50-11e4-874c-605cd6342415.png)

![FFT config](https://cloud.githubusercontent.com/assets/529196/5790354/d0f08506-9e51-11e4-9879-f0dc4c05323b.png)


6. Hybrid simulation configuration in OpenHybridSim
* Simulation type
* Interaction protocol
* Socket server port
* Socket server time out
* Configure the boundary

![hybrid simulation setting](https://cloud.githubusercontent.com/assets/529196/5790258/4be3b8dc-9e4d-11e4-9f3f-8dc3163fee8b.png)

***
