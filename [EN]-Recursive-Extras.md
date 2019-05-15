# New extra (variations) system
## Utility
**_Before proceeding, be sure to read the [Introduction](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Introduction)._**  

The current variation part system of GTA SA is very limited. This function aims to eliminate these limits.  
It works on a whole new system (without replacing the current game extras system), providing many advantages.  

### Strong points:
* Unlimited amount of extra parts (originally is only 6);
* Extras on literally any part of the vehicle, can vary doors, bumpers, wheels etc, including working damage. This allows the creation of different vehicles in the same file;
* Recursive system: When an extra is selected, it will select a _child_, and so on, creating a "grouping" where an extra will only appear if the other appears;
* You can define how many extras from each grouping will be selected;
* Possibility to add extras also on trains (originally is possible in all vehicles types except trains);
* Can be used in conjunction with the [Characteristics](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics) para criar variar características de um veículo.

### Weak points:
* If the player who download your vehicle mod doesn't have VehFuncs installed, all extras will be visible by default.
* Using extras on bumpers or wheels, when installing a tuning part on bumper or wheel, will delete that extras.

## Basics
The basic syntax is as follows:
[![](http://2.bp.blogspot.com/-Y0XBhDsFX0U/Wi6ziiCLQxI/AAAAAAAAQdA/u3wk3nigQjUlsL_Nhd6NDlbIuW2pEiEYACK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-en.png)](http://2.bp.blogspot.com/-Y0XBhDsFX0U/Wi6ziiCLQxI/AAAAAAAAQdA/u3wk3nigQjUlsL_Nhd6NDlbIuW2pEiEYACK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-en.png)
The above image is self-explanatory and already teaches you the basics of how it works.  
Note that the name "extra" is just an example, it can be anything else.  

Before proceeding I want to make it clear that the system is very flexible and convenient, you do not need to use too much memory, even, the names of the functions can be written in any order and as you please. In fact, each node doesn't even need some visible model inside it.  

If you want to do wheel variations, you need to read also about [Variable Wheels](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Variable-Wheels). [See an image](https://i.imgur.com/LErA2tt.jpg).

### Trigger 'f_extras'
`f_extras` is a "trigger", that is, a node that represents the starting point; it will always be visible, however, there doesn't have to be any model inside it, it can simply be a dummy (an empty node).  
All _childs_ of `f_extras` will be considered "extras". Note that they can have absolutely any name, don't need to be called "extras" as in the image above.  

### Suffix ':'
Read this as _"select X childs"_, for example `:2` will select 2 _childs_; `:1` will select 1 _child_ (the default); `:0` may select 1, or none.  
As said, if you use `:` by default will select 1 _child_, but if the _parent_ has only 1 _child_? So will have 50% of chances to the _child_ be selected. To force that the _single child_ always be selected (100% of chance), use the suffix `:1` on _parent_.
As said, you can use `:0` to create a chance to select no _child_. For example, there's 3 _childs_ and you want to select one of them, but you also want a chance to select none of them, just use `:0` on _parent_.
But probably what you will most use is the `:0+` or `:1+`. To understand, the `+` at the end is literally _"randomize up to maximum quantity"_, so, if you use `:0+`, it will select no one, or one, or some, or all _childs_! As so `:1+` will select at least one, or some, or all. In short, the number after `:` mean _"select at least this"_ and the `+` mean _"...randomly up to the maximum possible"_.  

### Damage
You can use extras inside damageable parts, as `bump_front_dummy`, just add normally inside it and include `_ok` or `_dam` at end of the extra part name as needed.   
It's important to remember that it's still necessary to have the original damage parts. That is, in this example, it's still necessary for your car to have some `bump_front_ok` and `bump_front_dam` otherwise the damage will be completely disabled, but don't put them inside the `f_extras` because it will not work correctly. [Here is a correct example of use](http://2.bp.blogspot.com/-kTJSb54e2jU/Wwa3zbiwGoI/AAAAAAAASC0/j5KgaxCQ66YC6NFAVUFtCV6ZuR71jIATQCK4BGAYYCw/s1600/crossfox-fox-zmodeler-extras.jpg).  
Note that VehFuncs treats the nodes `_ok` and `_dam` as normal extra parts, it doesn't make any connections between them, so you will usually organize them as _brothers_ having a _parent_ `:2`, according to the image above, and below:  
[![](http://4.bp.blogspot.com/-T3WROKsZsU0/XC0z4MhI5OI/AAAAAAAAUaI/CsP69aELmk0dfkN1ZT0KqJYH7AgUk2H7QCK4BGAYYCw/s1600/0.png)](http://4.bp.blogspot.com/-T3WROKsZsU0/XC0z4MhI5OI/AAAAAAAAUaI/CsP69aELmk0dfkN1ZT0KqJYH7AgUk2H7QCK4BGAYYCw/s1600/0.png)

### Characteristics
It is possible to use the [Characteristics](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics) along with extras, thus enabling the vehicle to have certain features based on which extras were selected.  
[![](http://2.bp.blogspot.com/-liSK9QOf8iQ/Wi6zqPpVnSI/AAAAAAAAQdI/0m2EgMe_O_gaisvHkQvQp4bBfwCRp7VpwCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-hierarchy-en.png)](http://2.bp.blogspot.com/-liSK9QOf8iQ/Wi6zqPpVnSI/AAAAAAAAQdI/0m2EgMe_O_gaisvHkQvQp4bBfwCRp7VpwCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-hierarchy-en.png)  
In the above example,  
* The mod will select randomly the extras `gas` or `cargo`;
* If select `gas`, will also apply a custom ID driver (190) configured at `drv=190` ("drv" from "driver") and the paintjob 1 configured at `pj=1` (from "paintjob"), which would be a gas truck painting;
* And what is that `:2`? How many _child_ extras will be selected;
* In this case, the childs of `gas` extra is `cylinders` and `interior`, will select both;
* `cylinders` have 2 extras which contains variations of cylinders, will be selected and 1 of them will appear;
* `Interior` has 3 extras and is set to select 2 extras (`:2`), so you will select 2 of 3: `magazines` and/or `bottles` and/or `crowbar`. If select `bottles`, there is also a chance to select `cup`;
* And if `gas` was not selected? Will be selected `cargo`;
* Selecting `carga`, the script will apply a custom driver of ID 160 or 161;
* And we have 2 extras: `furniture` and `rubble`, where if `rubble` is selected, will apply between 7 and 9 dirt level ("drt" from "dirty") (the setting goes from 0 to 9).  

If you find it confusing, that's fine, at the bottom of the page there's an easier example, but it's also important that you understand the basics of this.  

Read more about [Characteristics](https://github.com/JuniorDjjr/VehFuncs/wiki/%5BEN%5D-Characteristics).  

### Class selection
Right, we learned to put extras somewhere in the car, but how to communicate between different parts of the car?  
After all, for example, we want a decal to appear on the doors if a ladder appears on the roof (`chassis`).  
[![](http://1.bp.blogspot.com/-wePYNKLD4Wo/WkI8W2Xhh5I/AAAAAAAAQks/mA7bpKxvObMeifwf_hJF_af2quL-iHv8QCK4BGAYYCw/s600/uno-de-firma-escada.jpg)](http://1.bp.blogspot.com/-wePYNKLD4Wo/WkI8W2Xhh5I/AAAAAAAAQks/mA7bpKxvObMeifwf_hJF_af2quL-iHv8QCK4BGAYYCw/s1600/uno-de-firma-escada.jpg)  

[![](http://3.bp.blogspot.com/-TURZY6zKQNM/WkO2hCWV-VI/AAAAAAAAQlE/V-kOmlXdWessQG-dDE8YiB6fKoOcXBv9wCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-hierarquia-uno-en.png)](http://3.bp.blogspot.com/-TURZY6zKQNM/WkO2hCWV-VI/AAAAAAAAQlE/V-kOmlXdWessQG-dDE8YiB6fKoOcXBv9wCK4BGAYYCw/s1600/gta-sa-mod-vehfuncs-extras-hierarquia-uno-en.png)  
In the example above we have `f_class` that will select `unocompany` ou `unoold`. If `unocompany` is selected, the category will be defined `[unocompany]`.  
When you process door extras, you can apply the `companydecal[unocompany]`. Note that in the example there is a 50% chance that the decal will be applied or not. If you want to force the decal to always appear if the `[unocompany]` has been selected, in `f_extras_ok` and `f_extras_dam`, let `f_extras:1_ok` and `f_extras:1_dam`, so will always select, as explained [above](#suffix-).  

It's possible to create different versions/models of the car inside the same .dff, like this example:  
![](http://2.bp.blogspot.com/-kTJSb54e2jU/Wwa3zbiwGoI/AAAAAAAASC0/j5KgaxCQ66YC6NFAVUFtCV6ZuR71jIATQCK4BGAYYCw/s1600/crossfox-fox-zmodeler-extras.jpg) 

It's also possible to make a selection of several classes instead of just one.  
![](http://2.bp.blogspot.com/-UXF6ms1Bh2Y/WyMO_HFkpfI/AAAAAAAASQI/DcGe5G3Jsvgpych4aZ8aUq3zk1gZeailQCK4BGAYYCw/s1600/vehfuncs-multiclass.png)  
Note that you can use `:` and `+` on `f_class`.
The `_reset` do what the name says: clear all old classes to select only new ones.  

Would you like to control the chances of each class appearing? You can also use `[#]` in the category name inside `f_class`:  
![](http://4.bp.blogspot.com/-R0IcrkkDYhA/XDRYMhKrKXI/AAAAAAAAUd0/zLRPf95K6OEurj7afj3vKxviPGJX5rgEwCK4BGAYYCw/s1600/vehfuncs_class_percent.png)  
In this example, the class with `normal` name will be the most common, while `construct` will have half the chances of appearing (`[50]`) compared to `normal` (`[100]`).  
Note that the number goes from 1 to 100, but using `100` does not mean that it will appear "100% of the time". It is recommended that you use `[100]` in the most common class and from this choose the other numbers for the less common ones.
If you don't enter a value the mod will consider it as `100`.  

And in bigger cases, how about **subclasses**?  
The class selection system is similar to the extras, that is, recursive, if one is selected, will process the children, thus selecting several in sequence, as groups.  
![](https://3.bp.blogspot.com/-y-P_7zlnJ6M/XNG861Aw72I/AAAAAAAAVcQ/hw7l3mmLZ1Ix7b_Zxts638Ruuo9c1CLGwCK4BGAYYCw/s1600/00.png)  

You can also place characteristics in the name of the class, so the characteristics will be applied soon if this class is chosen.  
However, because of the 23-character limit, using the name in front is not always efficient. So you can create a node with a name that starts with `!` (It can be just a `!` Or any name, what matters is `!` at the beginning) to inform that below is not a class, but nodes with characteristics. All of them will be read and processed.  
![](http://2.bp.blogspot.com/-wZ1qouLIdLA/XNu2d4xVOGI/AAAAAAAAVfU/nbUBt6Mb-9o6pmkwNt4k4Q-OO9wcqLXzQCK4BGAYYCw/s1600/00.png)  
In the example above, if `f_class` selects `class1` and thus `class1a`, all those childs characteristics of `!characteristics` will be read.  

**Important:**  
* Only one category per node is supported.  
* The mod process the nodes from top to bottom, so the class selection should stay on top, preferably at the top of the model hierarchy.  
* The mod will consider `_` as the end of the class name, ie don't use `_` for the class name, use only one word. After `_` normally you will use characteristics.  
* It's necessary that the node has some name instead of only class name (apparently this is a ZModeler bug and it isn't required in 3DS Max). For example `[example]` is wrong; `part[example]` is correct, even so `_[example]` and `1[example]` are correct.  

**And what happens if we have _brothers_ from the same class?**  
If there are 2 nodes _brothers_ marked with the same class, the operation of choosing the extras will be exactly the same between them. However, if you have set the [suffix":"](#suffix-) as a number greater than the total of _brothers_, will first be selected among the _brothers_ from the same class, and then select the nodes that are left over that there's no category (very convenient, no?).

**See a last example similar to what we saw before. Inside ZModeler:**  
[![](http://2.bp.blogspot.com/-4hAmx5WChiQ/Wk0nMUEZ3yI/AAAAAAAAQrk/khiixHzmCTI_6_zobYpX7MLM7fuE6H6IwCK4BGAYYCw/s1600/vehfuncs-zmodeler-extras-en.png)](http://2.bp.blogspot.com/-4hAmx5WChiQ/Wk0nMUEZ3yI/AAAAAAAAQrk/khiixHzmCTI_6_zobYpX7MLM7fuE6H6IwCK4BGAYYCw/s1600/vehfuncs-zmodeler-extras-en.png)  

## Examples
### Tractor + Cart
Uses the extras system. In the cart is a great example of `:1+`.  
[Download](http://www.mixmods.com.br/2018/01/trator-valtra-685-carreta-sa-style.html)  
