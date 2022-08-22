# Creating a hat
Along with faces, hats are also declared in any lua file that gets automatically included by gmblox (any file in `lua/gmblox`), heres what declaring a hat looks like;
```lua
GMBlox.DeclareHat("Pot", "models/props_interiors/pot02a.mdl", Vector(-0, 6.9, -6.9), Angle(180, 0, 45), Vector(1.75, 1.75, 1.75))
```

The first argument `"Pot"` is the name

The second argument `"models/props_interiors/pot02a.mdl"` is the model

The third argument `Vector(-0, 6.9, -6.9)` is the position offset

The fourth argument `Angle(180, 0, 45)` is the angle offset

The fifth (and optional) argument `Vector(1.75, 1.75, 1.75)` is the scale of the model