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

# **Next, let's add some physical variables**

**This is the collisionbox of the mob, try to center your mob in it as best as you can for the best mob possible!**

`collisionbox = {-0.4, -0.0, -0.4, 0.4, 1.0, 0.4},

**This defines if a mob collides with the terrain. Setting this to false is useful for ghosts or entities similar.**

`physical = true,`

**This is how high a mob jumps.**

`jump_height = 5,`

**This is how much health a mob has.**

`health = 20,`

**This is the highest velocity a mob can hit a node in any direction before it takes damage.**

`hurt_velocity = 7,`

**This is the max velocity the mob can run.**

`max_velocity = 3, `

**This variable defines how fast a mob gets up to speed, slows down, and any matter of movement besides jumping. Keep this around the max_velocity speed for best result**

`acceleration = 3, `

**This defines how many seconds must pass before a mob can change states or direction**

`behavior_change_min = 3,`
`behavior_change_max = 5,`

**This decides whether the mob will float in water or sink to the bottom.**

`float = true,`

