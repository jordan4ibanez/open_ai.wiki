# **This mod is broken down into an easy to use API. Let's go through the steps.**


***


**The first step in making a mob using this mod is to create the table which houses all the mob's variables:**

`open_ai.register_mob("creeper",{})`

As you can see you do not need to include the mod name, as it will automatically be set.


***


**Next let's set some aesthetic variables:**

The visual can be "cube"/"sprite"/"upright_sprite"/"mesh"/"wielditem", whatever you'd like. But we'll use mesh for this example.
`visual = "mesh", --can be changed to anything for flexibility`

This is where you define the mesh you created.
`mesh = "creeper.b3d",`

The textures too.
`textures = {"creeper.png"},`

This is the animation table. You put the key frames of the animations you created for your mob here. For now there is only the walk_start and walk_end. The speed is the speed that the mesh plays at when the mob walks around.
`animation = { --the animation keyframes and speed`
	`speed_normal = 10,`
	`walk_start = 71,`
	`walk_end = 89,`
`},`


***
