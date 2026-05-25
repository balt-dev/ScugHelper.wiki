# Procedurally Generated Tilemaps

The Procedurally Generated Tilemap entity uses a Lua file with a custom, sandboxed API to generate a tilemap at runtime.

ScugHelper provides its own instance of Lua, and with it, its own restrictions:
- no `os`, `io`, `debug`, `package`, `loadfile`, `load`, `loadstring`, `dofile`, `coroutine`, `module`, `collectgarbage`, `newproxy`, `getfenv`, `setfenv`, `rawget`, `rawset`
- **no access to C# types**
- global variables are banned, must use `local`s only
- `require` uses an Everest content filepath, albeit with the `/` replaced with `.` (for example, `require "Assets.ProceduralTilemap.YourMod.library"`)
- `print` will log in the Celeste debug console, opening it if it's not already open

Lua files are reloaded on level exit, and when reloading the room with F5.

If two procedurally generating tilemaps use the same script, they will also share the same top level locals.

 All functions will have access to the tilemap's entity ID in the next update of ScugHelper.

ScugHelper also supplies its own small Lua API, accessible via:
```lua
local scughelper = require "scughelper"
```

The API is detailed below.

## API

> `scughelper.perlin(x: number = 0, y: number = 0, octaves: number = 5, persistence: number = 0.5, seed: number = 0): number`

Calculates [Perlin noise](https://en.wikipedia.org/wiki/Perlin_noise) at a given position.

> `scughelper.flags: table[boolean]` / `scughelper.counters: table[integer]` / `scughelper.sliders: table[number]`

Read-only tables that allow you to access the current session flags, counters, and sliders, including [Special Session Variables](Special-Session-Variables). You cannot set their values.

## Example

```lua
local scughelper = require "scughelper"

local seed = 0

return {
    -- runs before all foreground and background calls
    before = function(xOffset, yOffset, width, height)
        seed = math.random(-16777216, 16777216)
    end,
    -- runs for each foreground tile in the tilemap, returns a character tileset index or nil
    foreground = function(x, y, width, height)
        local perlinVal = scughelper.perlin(y / 32, x / 32, 5, 0.5, seed)
        local distance = (perlinVal - (((y + 48) / 105))) * 105
        if distance <= -1 + math.random() - 0.5 then return '1' end
        if distance <= 0 then return '3' end
    end,
    -- runs for each background tile in the tilemap, returns a character tileset index or nil
    background = function(x, y, width, height)
        local perlinVal = scughelper.perlin(y / 32, x / 32, 5, 0.5, seed)
        local distance = (perlinVal - (((y + 48) / 105))) * 105
        if distance <= 10 + (math.random() - 0.5) * 3 then return '3' end
    end
}
```

This will generate some basic dirt and snow hills and caves using perlin noise.

If a function's behavior isn't wanted, it can be left out of the returned table. Any omitted functions will default to doing nothing.