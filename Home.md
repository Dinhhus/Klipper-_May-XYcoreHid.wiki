Welcome to the Klipper-_May-XYcoreHid wiki!
1. Bed Leveling Calibration:
* Save profile bị lỗi -> delete tất cả các phần liên quan trong printer.config là OK
* 
2. Pressure advance:
Download and slice the :page_facing_up:[ Klipper3d pressure advance tower STL](https://www.klipper3d.org/prints/square_tower.stl) with your normal print settings (accelerations included).
The only modifications you should make are these:

120mm/s external perimeter speed
1 perimeter
0% infill
0 top layers
0 second “minimum layer time” / “layer time goal” / “slow down if layer print time is below”
Under filament cooling settings in PS/SS.
You can use ctrl+f to find settings by name.
High fan speed
Initiate the print.

After the print has *already started**, enter the following command:

(Direct Drive) TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=.0025
(Bowden) TUNING_TOWER COMMAND=SET_PRESSURE_ADVANCE PARAMETER=ADVANCE START=0 FACTOR=.025
You should now see increasing pressure advance values reporting to the g-code terminal as the print progresses.

* Certain patterns in your start g-code can cancel the tuning tower. \ * It does not matter how quickly you enter the command, as it is based on height.\ * Alternatively, you can temporarily add the tuning tower command after your start g-code.

Allow the print to run until it starts showing obvious issues/gaps. Then you may cancel.

Measure the height of the perfect PA (see :pushpin:[ images below](https://ellis3dp.com/Print-Tuning-Guide/articles/pressure_linear_advance/tower_method.html#example))

Ensure you are not measuring your Z seam corner.
There should be no signs of underextrusion before or after the corner.
It can help to shine a bright flashlight between the walls.
It is normal for there to be a small amount of bulge on the trailing edge. When in doubt, choose the lower value.
If the height differs between corners, take a rough average.
Calculate your new pressure advance value:

Multiply measured height by your FACTOR.
Add the START value (usually just 0).
See :page_facing_up:[ Saving Your Value](https://ellis3dp.com/Print-Tuning-Guide/articles/pressure_linear_advance/saving.html).