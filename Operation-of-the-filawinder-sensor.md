# Operation of the filawinder sensor

The sensor consists of one laser and four photosensitive cells.
When the filament is between the laser and the cells, it is detected and the filawinder starts up.


<p align="center"> <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/Capteur%20de%20pr%C3%A9sence%20fil%20(Diodes).jpg" width="40%"> </p> 

### Regulation of the filawinder speed

<p align="left"> <img src="https://github.com/LF2L/Green-FabLab/blob/master/Images/Photos/ZOOM%20Cells.jpg" width="30%"> </p> 
The four photosensitive cells are vertically aligned to allow speed regulation.

<div style="text-align:right" markdown="1"> The wire is detected by a cell; the rewinder starts to rotate.

If the speed at the extruder exit is higher than the winding speed, the wire will go down, it is then detected by the cell below and the rewinder accelerates.

 If the extruder output speed is higher again, the logic is the same.

If, on the other hand, the rewinder is now faster than the wire exit, it will rise, be detected by the top cell and the rewinder will then slow down.

The idea of the system is to regulate the winding of the wire so that it never touches the ground (winding too slow) and is not deformed (winding too fast). </div>
