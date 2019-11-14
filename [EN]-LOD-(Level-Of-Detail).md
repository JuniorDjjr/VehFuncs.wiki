## (this is a draft)

Use `<` and then some value to make the part render only if the camera is LESS than that distance.
Use `>` for the inverse.  

For example, `interior<1` will only make the interior node render when it is too close to the camera, if it is a little far away it will disappear.  

`interior<5` will be rendered from a good distance.  
So you can use `>5` on the low definition model, for example `interiorLOD>5`, so that when the car is a little far away, the normal interior disappears and the low definition model is rendered instead.  

The menu draw distance changes the result.  

It is not possible yet to use < and > at same time in same node.  

To give you a sense of the distance of each value (based on the maximum draw distance set in the graphics menu):  
![](http://1.bp.blogspot.com/-2mICVtLxrys/Xc0bjIoJcZI/AAAAAAAAW5k/WoHAzeae_ZAZk46t6CWbtzNn2KPrbqeCwCK4BGAYYCw/s1600/gta-sa-vehfuncs-lod-system.jpg)

_(this is a draft)_