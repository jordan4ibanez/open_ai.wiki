## The current features as of January 2nd, 2017 are as follows:

* The meshes of each mob use the walking speed to set it's animation speed, jumping mobs use their jumping animation
* Smooth movement thanks to this basic equation **(goal velocity - current velocity) x acceleration **. This equation is applied to the X and Y axis during standard horizontal movement. It's also applied to Y when the mob enters a special state (In water, climbing ladders), or if the mob flies or swims. 

**test**