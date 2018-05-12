# Parts that rotates
## Utility
**Before proceeding, be sure to read the [Introduction](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Introduction).**  

You can use from car engines to drone propellers; In the ventilation of the engine and in an internal ventilator of a truck.  
You can adjust the speed with a multiplier, just add `mu=FLOAT` on node name, for example `mu=0.5` for half speed.  

### gear
**Description:** A part that rotates with the engine on. Increases the rotation speed with gas pedal.  
**Examples:** `f_gear`, `f_gear_mu=1.5`.  
**Limits:** Currently, up to 8. Can be limitless in future.  

### fan
**Description:** A part that rotates with the engine on on a constant speed.  
**Examples:** `f_fan`, `f_fan_mu=1.5`.  
**Limits:** Currently, up to 4. Can be limitless in future.  