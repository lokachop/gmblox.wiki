# Creating a gear
Gears are declared in shared files under the `gmblox` folder, a valid example would be `gmblox/sh_bloxy.lua`

# Code structure
This is what an example gear looks like
```lua
local GEAR = {}
GEAR.name = "bloxycola" -- name of the gear
GEAR.desc = "bloxyyyy" -- optional
GEAR.icon = "gmblox/vgui/bloxy.png" -- optional

GEAR.model = "models/gmblox/bloxy.mdl" -- model
GEAR.modelOffset = Vector(-0.15, 0, 4) -- offset when held
GEAR.angleOffset = Angle(90, 0, 180) -- angle as to hold the item

GEAR.material = "" -- material to paint the worldmodel, can be empty
GEAR.useCooldown = 4 -- wait this many seconds before using again
GEAR.equipSound = "gmblox/bloxy_equip.wav" -- optional


-- THESE BOTH GET CALLED ON ALL CLIENTS
-- tr is a screentrace, this gets called as soon as the gear is fired
GEAR.clCallback = function(ent, tr)
	ent:RebuildActiveGear() -- tells client to remake the cs model at the new pos
end
-- this gets called whenever the delay is over
GEAR.clFinishedCallback = function(ent)
	ent:RebuildActiveGear() -- here we tell it to set the csmodel back where it was
end

-- this gets called serverside upon firing
GEAR.svCallback = function(ent, hitpos, shootpos, shootdir)
	ent:SetGearOffset(Vector(-6, 18.25, -8))
	ent:SetGearAngle(Angle(-45, 0, 0))

	ent:EmitSound("gmblox/bloxy_drink.wav")
end

-- this gets called serverside once the cooldown ends
GEAR.svFinishedCallback = function(ent)
	ent:SetGearOffset(Vector(0, 0, 0))
	ent:SetGearAngle(Angle(0, 0, 0))
end

GMBlox.DeclareGear(GEAR) -- declares the gear as a valid gear
```

# Callback list
These are all the possible callbacks you can use

# Clientside callbacks

- ## clCallback
  Called upon firing the gear on the client
  ```lua
  GEAR.clCallback = function(ent, tr)
  	-- tr is the screentrace
  	-- ent is the gmblox sent
  end
  ```

- ## clFinishedCallback
  Called once the cooldown is done on the client
  ```lua
  GEAR.clFinishedCallback = function(ent)
  	-- ent is the gmblox sent
  end
  ```
- ## clThinkCallback
  Called each tick while the gear is out on the client
  ```lua
  GEAR.clThinkCallback = function(ent)
  	-- ent is the gmblox sent
  end
  ```
- ## clUnequip
  Called once the gear is unequipped on the client
  ```lua
  GEAR.clUnequip = function(ent)
  	-- ent is the gmblox sent
  end
  ```
- ## clEquip
  Called once the gear is equipped on the client
  ```lua
  GEAR.clEquip = function(ent)
  	-- ent is the gmblox sent
  end
  ```

# Serverside callbacks

- ## svCallback
  Called upon firing the gear on the server
  ```lua
  GEAR.svCallback = function(ent, hitpos, shootpos, shootdir)
  	-- ent is the gmblox sent
  	-- hitpos is where the screentrace hit
  	-- shootpos is a where your projectile should originate from
  	-- shootdir is the shoot direction
  end
  ```

- ## svFinishedCallback
  Called once the cooldown is done on the server
  ```lua
  GEAR.svFinishedCallback = function(ent)
  	-- ent is the gmblox sent
  end
  ```
- ## svThinkCallback
  Called each tick while the gear is out on the server
  ```lua
  GEAR.svThinkCallback = function(ent)
  	-- ent is the gmblox sent
  end
  ```
- ## svUnequip
  Called once the gear is unequipped on the server
  ```lua
  GEAR.svUnequip = function(ent)
  	-- ent is the gmblox sent
  end
  ```
- ## svEquip
  Called once the gear is equipped on the server
  ```lua
  GEAR.svEquip = function(ent)
  	-- ent is the gmblox sent
  end
  ```

