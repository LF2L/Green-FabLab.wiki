| Table of Contents |
| ------------- |
| [CAO Model](#cao-model) |
| [3D Printed Components](#3d-printed-components) |
| [Laser cut Components](#laser-cut-components) |
| [Prototype 1 : Modification of the materiel feed funnel](#prototype-1-modification-of-the-material-feed-funnel) |
| [Prototype 2 : Modification of the materiel feed funnel](#prototype-2-modification-of-the-material-feed-funnel) |

### CAO Model 

### 3D Printed Components 


### Laser cut Components 


### Protoype 1 : Modification of the material feed funnel 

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


### Protoype 2 : Modification of the material feed funnel 