# Apply features inside .dff
## Utility
**_Before proceeding, be sure to read the [Introduction](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Introduction)._**  

There are cases in which the modeler wants certain characteristics to the vehicle, such as some custom driver, control the dirt level etc. Using this function in conjunction with the new extras system, everything becomes more interesting:
Let's say you created a truck, and want an extra variation of it for gas truck, but you also want that, if this gas extra is selected, also apply a paintjob and a custom driver.  
[![](http://2.bp.blogspot.com/-JjHpumytMcs/WkvtxejjAZI/AAAAAAAAQqA/AuHk3rS2oHMWcjXBmXs9DqAXan3JYtU0ACK4BGAYYCw/s600/gta-sa-vehfuncs-gas.jpg)](http://2.bp.blogspot.com/-JjHpumytMcs/WkvtxejjAZI/AAAAAAAAQqA/AuHk3rS2oHMWcjXBmXs9DqAXan3JYtU0ACK4BGAYYCw/s600/gta-sa-vehfuncs-gas.jpg)  
So, besides the extra, will also be applied a driver (ID 50, originally a mechanic) and a paintjob (1) to have a gas truck painting.  

You can see this complete example on [Recursive Extras](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Recursive-Extras).  

## How to use
Just apply a function name in any node inside vehicle's .dff. There's no mystery, but, remember that **the game only supports nodes with up to only 23 characters**.  
Even if it is not necessary, is highly recommended to you **use underline (`_`) to separate**, so avoiding 
Mesmo que não seja necessário, é altamente recomendado que você **use underline (`_`) para separar**, assim evitando unexpected things.  
For example `chassis_drv=50`, VehFuncs will search for `drv=`, will find, and change the driver ID by the model ID `50`.  
You can put it in any place, **except inside bumpers, doors etc**. You can also create a new dummy to this if you prefer. In fact, the node doesn't even need to have a name remainder, it works anyway. Feel free.  

## Why in .dff? Why not separate file?
VehFuncs work processing all vehicle nodes searching for functions. Apply the characteristics direct on the part name is great for mod performance, plus the power to use this along with the extras system, as stated above, leaving the mod much more dynamic.  
Using scripts or configuration files for vehicles is bad in many ways, both for mod performance and for modeler work. It is much more interesting for the modeler to apply the characteristics of the vehicle soon during the creation of it and to launch the vehicle without any additional file.

## Functions
### drv=ID
**Description:** Driver.  
**Parameters:** Model ID.  
**Example:** `drv=50`, `drv=190`.  
**Soon:** It will be possible to define more than one driver possibility, for example `drv=50,190` to select ID 50 or 190, or so `drv=50-55` to select between 50 and 55.  

### pj=ID
**Description:** Paintjob / Remap.  
**Parameters:** Paintjob /remap ID (from "1").  
**Example:** Use `pj=1` in an Elegy will apply the remap of the file "elegy1.txd". Originally the game supports 5 paintjobs. If in the future there are mods that increase this limit, you can apply up to 9 (if this happens, I can increase it to 99).  
**Note:** When applying a paintjob, it will also apply white (1) in primary color.

### drt=MIN-MAX
**Description:** Dirt (dirt level).  
**Parameters:** Use numbers between  `0` and `9`, where`0` is without dirt, and `9` is maximum dirt. Generally is configurated with a hyphen, as `MINIMUM-MAXIMUM` to randomly apply, but, you can also use `drt=NUMBER`.  
**Example:** `drt=0-3` apply some value between 0 and 3 of dirt, so, the vehicle will be clean or a bit dirty; `drt=6-9` applies between 6 and 9, so, very dirty; `drt=5` apply half of the dirt.  

### dexh=0|1
**Description:** Double exhaust (for double smoke, same as handling.cfg flag).  
**Parameters:** Use `1` to enable and `0` to disable the double exhaust smoke. If not set, will be used the default handling flag.  
**Example:** `dexh=1` on double exhaust [extra](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Recursive-Extras).  
