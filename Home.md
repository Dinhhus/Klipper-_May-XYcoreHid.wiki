Welcome to the Klipper-_May-XYcoreHid wiki!
1. Bed Leveling Calibration:
* Save profile bị lỗi -> delete tất cả các phần liên quan trong printer.config là OK
* 
2. Pressure advance:
Download and slice the :page_facing_up:[ Klipper3d pressure advance tower STL](https://www.klipper3d.org/prints/square_tower.stl) with your normal print settings (accelerations included).
[The only modifications you should make are these:](https://ellis3dp.com/Print-Tuning-Guide/articles/pressure_linear_advance/tower_method.html)

SET_GCODE_OFFSET Z_ADJUST=+0.05 MOVE=1

SAVE_CONFIG

BED_MESH_PROFILE LOAD="default2"