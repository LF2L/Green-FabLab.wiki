| Table of Contents |
| ------------- |
| [CAO Model](#cao-model) |
| [Laser cut Components](#laser-cut-components) |
| [3D Printed Components](#3d-printed-components) |
| [Prototype 1 : Modification of the material feed funnel](#prototype-1--modification-of-the-material-feed-funnel) |
| [Prototype 2 : Modification of the material feed funnel](#prototype-2--modification-of-the-material-feed-funnel) |

### CAO Model 

To find the right CAD model to feed the extruder, we used 2 tools : Quality Function Deployment and house of quality.
Quality function deployment (QFD) is a method developed in Japan beginning in 1966 to help transform the voice of the customer into engineering characteristics for a product. The original developer, described QFD as a "method to transform qualitative user demands into quantitative parameters.
The house of quality, a part of QFD is the basic design tool of quality function deployment. It identifies and classifies customer desires, identifies the importance of those desires, identifies engineering characteristics which may be relevant to those desires, correlates the two, allows for verification of those correlations, and then assigns objectives and priorities for the system requirements

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Quality%20function%20deployment.png" width="100%"><br>
</p> 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/House%20of%20quality.png" width="90%"><br>
</p> 

Thanks to these tools we know what to consider for the CAD model.So first we focused on attach. 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%20partie%20fixe.PNG" width="90%"><br>
</p> 

This piece perfectly matches the shapes of the extruder
Then we made a piece for avoid heat transmission and we wanted something that we can change at any moment.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%20partie%20mobile.PNG" width="90%"><br>
</p> 

And we add the bindings

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%20fixation.PNG" width="90%"><br>
</p> 

And we assembled them together.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%20Assemblage.PNG" width="50%"><br>
</p> 

### Laser cut Components 


### 3D Printed Components 

Cuurently No printed components 

### Prototype 1 : Modification of the material feed funnel 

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


### Prototype 2 : Modification of the material feed funnel 