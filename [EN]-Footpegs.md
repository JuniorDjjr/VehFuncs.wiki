# Footpegs opening on motorcycles and bicycles
## Utility
**Before proceeding, be sure to read the [Introduction](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Introduction).**  

A small detail for your motorcycles or bicycles: The front pedal opens if you have a rider, as well as the rear if you have a rump. Usually you will use 4 of these parts on your motorbikes.

Watch a video: https://youtu.be/ISWwoGEgJ7o

## How to use
Use `f_fpeg1` for the rider and` f_fpeg2` for the rump.
You need to inform some angle of rotation, and may have several angles at the same time.

### Examples:  
`f_fpeg1_ax=90` — will rotate 90° on X axis for rider.  
`f_fpeg2_ay=-90` — will rotate -90° on Y axis for rump.  
`f_fpeg2_ax=45_az=10` — will rotate 45° on X axis and 10° on Z axis for rump.  

Remember that [the game has a limit of 23 characters in the part name](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Introduction), careful not to exceed the limit.  
Remember that Y in game is Z in ZModeler.  

It's also interesting to note that it isn't necessary to use dummy.  