| Table of Contents |
| ------------- |
| [Prototype 1 : Modification of the material feed funnel](#prototype-1--modification-of-the-material-feed-funnel) |
| [Prototype 2 : Modification of the material feed funnel](#prototype-2--modification-of-the-material-feed-funnel) |
| [Prototype 3 : Modification of the material feed funnel](#prototype-3--modification-of-the-material-feed-funnel) |

## Prototype 1 : Modification of the material feed funnel 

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


## Prototype 2 : Modification of the material feed funnel 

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

Thanks to these tools, we have been able to model on Onshape (Computer Aided Design Software) a set of parts to meet the customer's needs. 

#### First modeling:

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%201.PNG" width="40%"><br>
</p> 

##### Operating principle : 

Theory: The lower part of the assembly allows attachment to the extruder.
Piece 1 comes on the extruder. While the piece 2 is nested in the locations provided in the piece 1. They serve as anchors.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%202.PNG" width="80%"><br>
</p> 

Part 3 provides a feed closer to the extruder (just above the endless screw of the extruder). It fits in the piece 1. It limits the heat transfer due to conduction, which could cause a jam following several pieces of PLA that would have merged because of the heat

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%203.PNG" width="80%"><br>
</p> 

The material from the feeding systems enters the upper part (part 8) of the assembly. It is then subdivided by a rotary device (part 7), which allows to convey the material in smaller quantities to the extruder. The part 7 is placed on an axis allowing free rotation (part 6). The axis is itself supported by the part 5 which allows the connection with the upper part (part 8).

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%204.PNG" width="80%"><br>
</p> 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%205.PNG" width="80%"><br>
</p> 

The lower and upper assembly are connected by piece 4.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%206.PNG" width="80%"><br>
</p> 

All plans available on Onshape : https://cad.onshape.com/documents/f7170a54f768e3b85758f973/w/4ca01c4252f5be39aa8df6b4/e/6c2f602fc22fa08c4576ac07

#### First prototype:

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%2013.PNG" width="40%"><br>
</p> 

Parts 5 to 7 were not assembled to the prototype for various reasons. Parts 6 and 7 being cylindrical, their realization with a laser cutter proved complicated or impossible. We have worked around the problem by 3D printing piece 7.

### 3D Printed Components : 

Piece 7 realized in 3D thanks to the Sigmax printer

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%2014.PNG" width="40%"><br>
</p> 

The advantage of making a 3D part is that the weight is evenly distributed. The weight of the piece realize in 3D is 54 grams. For a piece of this size, the weight is quite high. Which requires a greater contribution in terms of generating rotation.

### Laser cut Components : 

Apart from this piece 7, all the others have been done thanks to lasercut TITAN

The piece 6 did not need to be realized in 3D or with the lasercut TITAN, an aluminum rod makes it possible to answer to its primary functions. We just change the diameter of the piece 7.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%209.PNG" width="80%"><br>
</p> 

Once the assembly of the piece 5,6,7 completed, we observed a difficult rotation of the piece 7. This difficult rotation is due to the friction between the piece 7 and 5 mainly, but the weight of the piece 7 has also an influence.

For these reasons we decided not to assemble these parts together. Nevertheless we have thought about possible solutions to overcome this problem:
- Reduce the filling of the part 7 when printing.
- Placement of ball bearings between part 6 and 7
- Reduce the dimensions of the part 7 to avoid contact with the part 5 (the part 5 is achieved by the laser cutter, when gluing the different parts together, the ribs can varied).

#### First try :

We then made a first test with this prototype. We did not use the feeding system because we wanted to adjust the PLA flow manually. In addition we could not connect the feeding system to our prototype (no connector).

<p align="center">
  <a href="https://drive.google.com/open?id=1cOHuY-upHQYgzxWzOPdMPLvg2FUNa53q">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Thumbnails.jpg" width="70%"><br>
  </a>
</p>

##### Results

After pouring a significant amount of recycled PLA into our system we found a jam. Indeed, without human intervention jamming often appeared. The stuffing is located at the piece 3. Moreover with an angle of 45 ° the passage of the PLA in the piece 4 was not optimum

#### Conclusion :

We need to improve our system to correct this stuffing problem, and also improve the PLA passage in piece 4, so that we do not have a problem with an acute angle of the extruder more important

#### Second modeling

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%2010.PNG" width="40%"><br>
</p> 

We thought our concept differently to overcome the problems previously encountered. While removing parts 5 to 8 because we could not test them. So we concentrated on parts 1 to 4. In the first test we found that the stuffing is located mainly in part 3. We have therefore deleted. And we modified part 4 in order to improve the passage of the PLA in this part. The new part fulfills the functions to be performed in part 3 above (The part allows a feed as close as possible to the extruder (just above the endless screw of the extruder).She comes to nest in the part 1).

New piece 4 : 

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%2020.PNG" width="40%"><br>
</p> 

#### Second prototype

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capture%2015.PNG" width="40%"><br>
</p> 

The assembly proved difficult, it is not easy to correctly place the inclined parts.

#### Second try

We then did a second test with this prototype. We did not use the feeding system because we wanted to adjust the PLA flow manually. In addition we could not connect the feeding system to our prototype (no connector).

<p align="center">
  <a href="https://drive.google.com/open?id=1i-JgG8OYvRVnuZOsZHGkcBW72Qj5N_5i">
   <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Thumbnails.jpg" width="70%"><br>
  </a>
</p>



##### Results 

After pouring small amounts of recycled PLA into our system we found no jams but the quality of the extruded filament was not optimal. We then poured a large amount of recycled PLA and found no jams, but the quality was not better

#### Conclusion 

We need to do more testing to ensure the reliability of our system. Parts 1 and 4 fit together properly. Nevertheless a system of connection between the 2 parts can be envisaged.


#### Third try

We then did a third test with this prototype. We did not use the feeding system because we wanted to adjust the PLA flow manually. In addition we could not connect the feeding system to our prototype (no connector).

<p align="center">
  <a href="https://drive.google.com/open?id=1iIw9BeL8RmWNIAMc1NfwTfEEKsUzLAor">
   <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Thumbnails.jpg" width="70%"><br>
  </a>
</p>


##### Results 

A large quantity was injected to start. Then afterwards, we poured small quantity when we thought it was necessary. We got a satisfactory coil. We had 2 jams. These jams was due to piece of plastic too big. As you can see in the picture just below.

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/20181030_163527.jpg" width="40%"><br>
</p> 

#### Conclusion 

We need to do more testing to ensure the reliability of our system. Parts 1 and 4 fit together properly. Nevertheless a system of connection between the 2 parts can be envisaged. Indeed after 1h30 of operation, we observed a lifting of the piece 4. The worm of the extruder, had ejected the plastic. The plastic was accumulated between the part 1 and 4 which to cause its raising. And we have to take care of plastic that we send to the extrusion system

## Prototype 3 : Modification of the material feed funnel 

#### Realization of the "Extruder Entry" part

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Enr%C3%A9eeExtru.PNG" width="20%"><br>
</p> 
This is the part that will be placed as close as possible to the extruder. The only connection points are at the fixing screws on either side of the worm. 

We decided to limit the contact points between the part and the extruder to avoid thermal conductivity, so that the PLA granules do not melt before passing through the heating collars.

Once the part has been modeled on SolidWorks, it is exported to the "Cura" software. This program is required to print a part with the Sigmax printer.

#### Realization of the "funnel" part

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Entonnoir01.PNG" width="30%"><br>

This part is necessary to allow vertical insertion of material when the extruder is oriented at 60°.

We have designed its shape so that the PLA pellets are oriented primarily towards the rear part of the auger.

#### First test

<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/2pieceplastiquesmont%C3%A9es.jpg" width="40%"><br>
</p> 

We tried to launch the extruder by assigning a value of 20°c for T2 and T3. By conduction, T2 and T3 are never maintained at 20°c. The extruder then goes into safety. 
During normal operation, we realize that after about 30 minutes, our parts made in 3D printing deform. We notice that the stainless steel fixing screws are very hot. 

So we decided to make the same piece of wood.
<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Entr%C3%A9eExtrubois.jpg" width="40%"><br>
</p> 

In order to avoid any contact of parts with the fixing screw, we widen the diameter of the funnel holes.

This expansion combined with the deformations caused by thermal transfer weakened the part, which eventually broke.

We decided to reproduce a wooden base using a laser cutting machine.
<p align="center">
  <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/NouvellebaseEntonnoirbois.jpg" width="40%"><br>
</p> 
