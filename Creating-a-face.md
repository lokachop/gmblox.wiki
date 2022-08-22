# Creating a face
Faces are declared in any lua file that gets automatically included by gmblox (so any file under `lua/gmblox`), here's an example to a simple face below
```lua
GMBlox.DeclareFace("normal", "gmblox/face_background", "gmblox/vgui/smile-background.png")
```
The first string `"normal"` is the name of the face

The second string `"gmblox/face_background"` is the path to a .vmt texture (used for texturing the actual head) 

The third string `"gmblox/vgui/smile-background.png"` is the path to a .png texture (for the customize menu)

So if you wanted to make a face called `"epic"` with the vmt texture `"addonname/face_epic"` and .png texture `"addonname/pngtex/face_epic_background.png"` you would do:
```lua
GMBlox.DeclareFace("epic", "addonname/face_epic", "addonname/pngtex/face_epic_background.png")
```