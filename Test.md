## Position of the system equipment:

•	Extruder inclined at 60°, Δ extruder/ground outlet = 45,5 cm.

•	Wire presence sensor placed on the ground,

•	Extruder/sensor distance = 95cm

•	Reel system placed on the floor,

•	Sensor/reel distance  = 52cm

•	Extruder/reel distance = 147cm.

<img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/teste.PNG" width="50%"> 

## Parameter setting of th extruder :

•	Speed = 5rpm

•	T1 = 170°

•	T2 = 165°

•	T3 = 150°

•	Fan = 100%

## Start-up 

Each time the extruder is started (initially cold), its speed is 33rpm (maximum speed) and gradually decreases to the desired speed.


## Observation of operation (1)

-	The reel rotates too fast in relation to the extruder's wire output speed. This has the effect of creating a tension on the filament, which is still deformable, resulting in a decrease in diameter.

-	Deformation of the filament due to its own weight.


## Observation of operation (2): increase in extruder speed

-	The wire is too close to the ground and is no longer detected by the photoresist: the reel no longer rotates.

Note: According to the Arduino program, if the wire detected by the lowest photoresistance exits its collection field without being detected by one of the other three photoresistors, the speed of the reel must increase.

Modification: We decide to change the photoresist; the collector part of the system (collection + reel) works again as planned in the initial program.

## Observation of operation (3): variation of extruder speed

Speed = 8rpm. 

The filament is too thin; it is under too high tension, which has the effect of decreasing its diameter.

Speed = 10; 12; 15; 18rpm…

The filament is too thin; it is under too high tension, which has the effect of decreasing its diameter.

…Speed = 27rpm.

The filament is no longer under tension due to the speed of the reel.

Speed = 30rpm.

The reel rotates smoothly. Since the speed at the exit of the extruder is relatively high, the position of the filament at the photoresist level varies between the lowest photoresist and the ground. 
The reel increases its speed to catch up, decreases it (having returned to the sensor), then increases it again. 
These speed variations have the effect of stirring the filament and causing it to undergo an unacceptable tension. 

## Remarks/Questions

•	At the exit of the extruder, the filament is pulled too quickly forward. Would it be interesting to increase the distance covered vertically before winding the filament?
If the effect of the weight of the filament and a factor of decrease in filament diameter, increasing the altitude could make the problem worse.

•	Find the ideal ratio between extruder output speed and winding speed.






