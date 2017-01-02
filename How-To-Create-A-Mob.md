##  **This mod is broken down into an easy to use API. Let's go through the steps.**


***


# **The first step in making a mob using this mod is to create the table which houses all the mob's variables:**

`open_ai.register_mob("creeper",{})`

As you can see you do not need to include the mod name, as it will automatically be set.


***


# **Next let's set some aesthetic variables:**

**The visual can be "cube"/"sprite"/"upright_sprite"/"mesh"/"wielditem", whatever you'd like. But we'll use mesh for this example.**

`visual = "mesh",`

**This is where you define the mesh you created.**

`mesh = "creeper.b3d",`

**The textures too.**

`textures = {"creeper.png"},`

**This is the animation table. You put the key frames of the animations you created for your mob here. For now there is only the walk_start and walk_end. The speed is the speed that the mesh plays at when the mob walks around.**

`animation = {`

	`speed_normal = 10,`

	`walk_start = 71,`

	`walk_end = 89,`

`},`

**This is the direction the mob's mesh faces in. If your mob is facing sideways or backwards, try tweaking this setting in 90 degree intervals.**

`automatic_face_movement_dir = 90,`

**This defines whether or not the mob makes footstep sounds when moving around**

`makes_footstep_sound = true, `

**Defines the scale of the mesh model. X is width, Y is height**

`visual_size = {x=2,y=2},`


***

