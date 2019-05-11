# Settings for emergency lights
## Utility
**_Before proceeding, be sure to read the [Introduction](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Introduction)._**    

Originally GTA SA uses the end of the .txd file name to determine the paintjob number. The problem is that names like `NRG500` would have paintjob `NRG5001`, so the game be confused, so it's originally impossible to use paintjobs in these cases.  


## How to fix

Having VehFuncs installed, just use an underline (`_`) followed by the number, and it will work.  

That is, if you want paintjobs on the NRG500, the name of the paintjob .txd file should be `nrg500_1.txd`, `nrg500_2.txd`, and so on. Want to the AT400? Then `at400_1.txd` etc.  

Originally the game only supports 5 paintjobs, but this system is adapted if some mod a day increases the limit number.  
Remember that you can set the paintjob using the [characteristic](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics) `_pj=`.  