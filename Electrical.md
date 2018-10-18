| Table of Contents |
| ------------- |
| [Electronical Part](#electronical-part) |
| [Use of the hopper](#use-of-the-hopper) |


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
