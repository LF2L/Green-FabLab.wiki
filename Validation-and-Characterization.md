| Table of Contents |
| ------------- |
| [Protocol : Installation and connection of the hopper](#protocol-:-installation-and-connection-of-the-hopper) |
| [Setting the "Angle" and "Time" parameters of opening](#setting-the-"angle"-and-"time"-parameters-of-opening) |
| [Modification of the material feed funnel](#modification-of-the-material-feed-funnel) |
| [System operating principle](#system-operating-principle) |


### Protocol : Installation and connection of the hopper

**Step 1 :** Position the hopper and connect the pipe. 

**Tip :** To avoid leaks and splashing of granules, it is necessary to connect the hopper tip to a pipe that allows the granules to be fed to the extruder funnel. In addition, if the hopper is not completely in front of the extruder funnel, a pipe angle must be provided to allow the granules to slide correctly towards the extruder. 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Etape%201%20tr%C3%A9mie.PNG" width="90%"><br>
</p> 

**Step 2 :** Connect the electronic box 

**Tip :** If the USB cable is not already connected, connect the USB adapter to the electronics box and connect the other end cap to another USB source (The USB end cap is the only way to power the electronics box. Be careful not to use any other port on the card as this may damage the electronic equipment.). The ON indicator lights up green if the plug is properly connected.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Etape%202%20tr%C3%A9mie.PNG" width="90%"><br>
</p> 

**STEP 3 :** Switch on the electronic box 

**Tip :** Switch on the system by simply pressing the ON/OFF button. The system will activate and the LED will light up red.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Etape%203%20tr%C3%A9mie.PNG" width="90%"><br>
</p> 

**STEP 4 :** Switch off the box 

**Tip :** Before switching off the extruder, switch off the electronic box. To do this, press the ON/OFF button when the hopper system is stopped. The case and LED light go out.

### Setting the "Angle" and "Time" parameters of opening  

**STEP 1 :** Switch on the electronic box and check that the red LED light is on 
Switch on the system by simply pressing the ON/OFF button. 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Etape%203%20tr%C3%A9mie.PNG" width="90%"><br>
</p> 

**STEP 2 :** Set the "Angle" and "Time" parameters

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Etape%202%20angle.PNG" width="90%"><br>
</p> 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Etape%202%20A%20angle.PNG" width="90%"><br>
</p> 

The right button adjusts the angle from 0 to 150° and the left button adjusts the opening time of the pellet tank from 0 to 3 seconds. 

**Note :** The settings of these buttons can be made continuously even after the system has started.

### Modification of the material feed funnel 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Xcalibur.PNG" width="90%"><br>
</p> 

The extruder is supplied with a material feed funnel for horizontal use. The machine is now placed on a structure that can put it in an angle of 60° to 90°. Materials such as PLA ball bearings are used to feed the extruder and the auger is not fed at its height.  The objective is to create a funnel with an angle to try to optimize the filling. 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Entonnoir.PNG" width="90%"><br>
</p> 

At first the funnel had a wide shape, the material has difficulty getting into the worm screw. Walls are made to slide the granules directly into the auger. 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/entonnoir%20parois.PNG" width="90%"><br>
</p>

Thanks to this wooden funnel, the diameter of the filament increases. 


### System operating principle

The final system consists of an opening hopper operated by rotating a motor (itself controlled by an electronic box).

The opening system consists of a plug held by a connecting rod and is held in axis by elastic bands. When the engine is rotating, the lowering of the connecting rod transmits a pulling force to the fuel cap. This one lowers and in turn allows the passage of the granules to the extruder.

The motor rotation is controlled by the Arduino in the control box. The Arduino activates the motor when the photoresistance present at the funnel of the extruder receives the luminous flux emitted by the LED. The program developed in the Arduino allows a motor rotation from 0° to 150° and an opening time from 0 seconds to 3 seconds.
