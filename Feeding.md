## Feeding System

To feed the system, the device used to facilitate the feeding of granules is a hopper. A hopper is an inverted pyramid-shaped funnel that allows a substance to be treated to be discharged. 

The system is powered by virgin PLA, recycled PLA or ABS.  

**Virgin PLA :** Polylactic acid (Polylactic acid) is a vegetable plastic material, commonly using corn starch as a raw material. It is the main raw material of natural origin used in 3D printing. PLA is used in 3D printing and is one of the standard materials for this technology. 

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Students/3-Eudes/GF-0061.jpg" width="40%">  
</p>

**Recycled PLA :** The Lorraine Fab Living Lab, in accordance with European directives aimed at a circular economy in the medium term, is adopting a green and sustainable approach. The wish is to reuse this plastic by recycling it and regenerating it as suitable yarn for the platform's 3D printers. 

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Students/3-Eudes/GF-0014.jpg" width="40%">  
</p>

**ABS :** Acrylonitrile Butadiene Styrene is a thermoplastic polymer with good impact resistance, relatively rigid, lightweight and moldable.  In wire form, it is used in 3D printers. 

The aim is to set up a system for feeding the extruder with granules, allowing a controlled flow of these granules. The hopper must be able to prevent an accumulation of granules from forming at the inlet of the auger. In addition, it is also a means of preventing blocks of granules from forming under the influence of temperature and obstructing the passage leading to the auger. 

The feeding system is a device used to simplify and automate the feeding of granules to the extruder of the Lorraine Fab Living Lab. This equipment is controlled by an electronic box that allows the device to be operated and the time and angle of opening of the tank cap to be set. 


![Feeding system](https://drive.google.com/uc?id=1Ku2_Bplpt206_cln4syvTO0jUuhZHuI7)
*Feeding systems developed at LF2L*


### Electronical Part
The electronical part is based on :  [https://www.arduino.cc/](https://www.arduino.cc/)

**Arduino Uno :**

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Partie%20%C3%A9lectrique.PNG" width="70%">  
</p>

Digital : These pins are outputs whose state can vary between "high" and "low". They are used in particular to control the rotation of the motor. The pins marked PWM can also be used as power supplies if their states are set to "high". 

USB : This socket allows you to connect the ARDUINO card to the PC to transfer the program. It is also used to power the ARDUINO board. 

MICRO Controller : This electronic component is the brain of the card. It contains the ARDUINO program. 

POWER : Different pins to supply additional modules with 3.3V - 5V or 12V 

Analog IN : Analog input allowing to recover the status of sensors in particular. 

**Module L298N :**

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Module%20L298N.PNG" width="90%">  
</p>

This card allows the engine to be electronically controlled. The ARDUINO card alone is not sufficient for the rotation of the latter. An H-bridge (electronic mounting), as integrated in module L298N, is required.

**Motor NEMA 17 :**

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Moteur.PNG" width="90%">  
</p>

This motor transforms electrical energy into mechanical energy to move the system. The NEMA 17 motor is a stepper motor. This allows us to precisely control the angle given to it.

**Photoresistance and LED module :**

These two remote modules are divided into two parts: 
- A white LED module that scatters light. 
- A photoresistance module to capture the light scattered by the LED. 

Depending on whether there are granules between the LED and the photoresistance or not, the photoresistance does not receive the same amount of light and therefore its resistance value varies. Depending on this value received by the ARDUINO card, the granule distribution system is activated.

**Schematic diagram of the principle :** 

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Module%20photor%C3%A9sistance%20et%20LED.PNG" width="90%">  
</p>

The activation threshold of the system is defined according to the value received by the photoresistance and the luminous power emitted by the LED. The LED is supplied with 5V in series with a resistor of 220Ω. The photoresistance is supplied in 5V in series with a resistance of 10 kΩ. 
Operating value : 
The values below have been retrieved from the serial monitor of the ARDUINO software. Completely obstructed photoresistance case (complete black) = 650. 11 

Photoresistance case directly illuminated by the LED = 850. The threshold has been set at 800 in the ARDUINO program.

- For tutorials : [https://www.arduino.cc/en/Guide/HomePage](https://www.arduino.cc/en/Guide/HomePage)

**Wiring diagram electrical box :** 

<p align="center">
 <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Schema-electrique.jpg" width="90%">  
</p>

### Use of the hopper 

This equipment is controlled by an electronic box that allows the device to be operated and the time and angle of opening of the tank cap to be set. 

**Electronic box - Bottom view :**
<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Boitier%20%C3%A9lectronique.PNG" width="90%"><br>
</p> 

### Installation and connection of the hopper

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

