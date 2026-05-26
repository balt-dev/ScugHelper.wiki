# Triggers
---
## Debug View

Forces the debug view to always be enabled whenever the player enters this trigger.

It is important that the player properly leaves this trigger, or the internal value tracking whether to force debug view on will fall out of sync.

## Level End

When the player enters this triger, ends the level.

Config options:
- `ShowCompleteScreen` - Whether to show the Chapter Complete screen after the screen transition.
- `ShowSpotlight` - Whether to use the spotlight wipe instead of fading to black.
- `ScreenWipe` - Whether to skip the ending screen wipe entirely. 

## Save Touch Switches

Saves all touch switches that are activated in the current room in the session flags.

When the player enters this trigger, the state of every touch switch in the room will be saved to flags of the naming convention `ScugHelper.TouchSwitch.{Room name}:{Entity ID}`.
For example, a touch switch of ID 123 in a room named `a00` would have its state saved to the flag `ScugHelper.TouchSwitch.a00:123`.

When a room is entered, any touch switches with a matching flag set will be automatically turned on, whether this trigger or something else set the corresponding flag. 

## Teleport
Trigger that acts like the Teleport Gate. See: [the documentation for the Teleport Gate](Entities#teleport-gate).

## Seeker Trigger
Trigger that activates the effect of the Seeker Refill. See: [the documentation for the Seeker Refill](Entities#seeker-refill).

## Count Entities
Counts the number of entities in the current room that are of a given list of SIDs, and sets a given counter to the total.

## Death Effect
Plays a custom death effect at a given position, with a custom color, texture, and count.

## Camera Center
Smoothly snaps the camera to the player's X or Y position.

## Dash Restriction Trigger
Snaps the player's dash to the closest from a set of directions. Inspired by Starfish by casju0.

## Limbo Glitch State
Enters the limbo glitch state, normally attained by teleporting the player with a room reload shortly after death. Go play [Limbo by Somera](https://gamebanana.com/mods/632731) if you don't know what this is.

## Exits Limbo Glitch State
Exits the limbo glitch state. Go play [Limbo by Somera](https://gamebanana.com/mods/632731) if you don't know what this is.

## Regenerate Procedural Tilemaps
Regenerates all procedural tilemaps in the room.
See the page for [Procedurally Generated Tilemaps](Procedurally-Generated-Tilemaps).

## Unstuck
Tries to remove the player from any solid they may be stuck in, or kills them if it can't.

## Sandboxed Lua Trigger
See the page for the [Lua API](Lua API).