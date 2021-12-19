## Let's make a mod
To start out, let's make a simple automation that multiplies all bolts you get. This will work for Ratchet & Clank 1 and Up Your Arsenal, so it's up to you which game you want to make it for. 

## Creating `patch.txt`
In the `mods`-folder in the same folder with `racman.exe` create a new folder under the game you want to create an automation and make `patch.txt`. E.g. for Ratchet & Clank 1 it would be `mods/NPEA00385/<mod_name>/patch.txt`. In `patch.txt` you can have a readable mod name, author name, project link, etc. Sample `patch.txt`:
```yaml
#- name: Mod name
#- author: Author name
#- href: https://link-to-project
#- version: 1.0
#- description: Human-readable description that shows up in RaCMAN when the mod is selected.

automation: main.lua
```
The `automation` directive at the bottom points to the main Lua automation file which you put in the same folder as `patch.txt`.

## Lua scaffolding
The Lua files you point to with the `automation` directive in `patch.txt` need to have 3 functions, otherwise the mod will not load. Example scaffolding:
```lua
-- Function that runs once when the automation is loaded.
function OnLoad()

end

-- OnTick runs ever 16ms, so that should be about 60 times per second
-- The `ticks` argument is the current tick, it counts up by 1 for every tick.
function OnTick(ticks)

end

-- This function runs as the mod is being unloaded, either through an execution error or the user unloading the mod manually
function OnUnload()

end
```

## Multiplying bolts
In the `OnLoad`-function add the current line of code to get the current amount of bolts:
```lua
current_bolts = ratchet.bolts
```
Since, in Lua, variables are global by default, this creates a variable holding the current amount of bolts that you can use in any function later on. In `OnTick` we want to know when the player has collected more bolts. `OnTick` runs every 16ms, to match 60FPS, and so in `OnTick` we want to get the difference between bolts now and bolts last tick. 
```lua
local difference = ratchet.bolts - current_bolts
```
We make this a `local` variable instead of a global variable because we don't need to use it across different functions. Now we need to multiply the difference. 
```lua 
current_bolts += difference * 2
ratchet.bolts = current_bolts
```
We set `current_bolts` first and then set `ratchet.bolts`. In this order we make sure we don't need to read PS3 memory unnecessarily because we consider that an expensive operation. Sometimes players spend their bolts so we want to make sure we're only multiplying bolts when the difference is positive. Replace the bolt multiplier code to this:
```lua
if difference > 0 then
    current_bolts += difference * 2
    ratchet.bolts = current_bolts
end
```

## Finishing
That's it for this simple project. In the end all of your code should look like this. 
```lua
-- Function that runs once when the automation is loaded.
function OnLoad()
    current_bolts = ratchet.bolts
end

-- OnTick runs ever 16ms, so that should be about 60 times per second
-- The `ticks` argument is the current tick, it counts up by 1 for every tick.
function OnTick(ticks)
    local difference = ratchet.bolts - current_bolts

    if difference > 0 then
        current_bolts += difference * 2
        ratchet.bolts = current_bolts
    end
end

-- This function runs as the mod is being unloaded, either through an execution error or the user unloading the mod manually
function OnUnload()

end
```
`OnUnload` can stay empty because there's nothing we need to reset or unload when the automation is unloaded. 