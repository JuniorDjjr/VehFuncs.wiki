# Fix textures with alpha mask
## Understanding
The game applies a different part rendering mode if it has any alpha transparency material other than `255` (maximum value), however, it is common for modders to use textures with transparency, and the game does not originally make this fix in these cases.  

## Fix
It's possible to universally fix it, but causes problems in previously created vehicles, therefore VehFuncs brings this fix manually by adding the `*` character at the end of the node name, for example `decal*`.  
![](https://2.bp.blogspot.com/-hzL2rr-OfFw/W3DwKaVGPeI/AAAAAAAAS-A/Ph3yxI9n76wUb2wUN5eBwL0NY4TMFg55gCK4BGAYYCw/s1600/gta-sa-vehfuncs-alpha-mask-fix.jpg)  
Even if it's not overkill, it's good to avoid and try only changing the node hierarchy order, but don't worry so much because the performance difference is very small.  