# **This mod is broken down into an easy to use API. Let's go through the steps.**

**The first step in making a mob using this mod is to create the table which houses all the mob's variables:**

`open_ai.register_mob("creeper",{})`

As you can see you do not need to include the mod name, as it will automatically be set to **open_ai:**

**Next let's set some aesthetic variables:**

The visual can be "cube"/"sprite"/"upright_sprite"/"mesh"/"wielditem", whatever you'd like. But we'll use mesh for this example.
`visual = "mesh", --can be changed to anything for flexibility`

This is 
`mesh = "sheeptest.b3d",`
`textures = {"sheeptest.png"},`
`-- sheared textures = {"sheeptest-sheared.png"},`
`animation = { --the animation keyframes and speed`
	`speed_normal = 10,--animation speed`
	`stand_start = 0,--standing animation start and end`
	`stand_end = 60,`
	`walk_start = 71,--walking animation start and end`
	`walk_end = 89,`
`},`