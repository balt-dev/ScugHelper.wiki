# Entities

---

## Gates

Gates are infinitely thin lines that perform some action when crossed.

Gates perform collision checks based on the line between the player's `PreviousPosition` and their current `Position`, as well as the same line shifted to the top of their hitbox.

### Refill Gate

When a refill is placed on top of this gate, it loses its collider, and is instead collected when the player touches this gate. Has faint particles to show where the gate is.

### Teleport Gate

Teleports the player to a specific position. Teleport gates work between rooms, keeping the player's velocity. Also sets the player's `PreviousPosition`.

### Speedcheck Gate

Performs some comparison on the player's speed, and either kills them, sets their speed, or sets some flag, if the comparison succeeds.

### Holdable Gate

When a holdable is placed on top of this gate, it loses its collider, and is instead grabbed when the player touches this gate. Has faint particles to show where the gate is. Destroyed when the holdable is grabbed.

### Collide Gate

Performs a player collision check at some specific position when crossed.

### Flag Gate

Sets a flag's state when crossed.

### Jellyfish Fizzle Gate

Fizzles any jellyfish that cross it.

### Sandboxed Lua Gate

See the page for the [Lua API](Lua API).

---

## Refills
### Grounded Refill

Acts like a normal one-dash/two-dash refill, but is only replenished when the player touches safe ground.

### Hiccup Refill

Instantly makes the player hiccup.

### Midair Refill

When collected, allows the player to perform a wallbounce, super, or hyper in midair. Consumed when any of these are performed.

### Freeze Refill

When collected, freezes the game until any of the Jump, Dash, Grab, or Crouch Dash buttons are pressed. 

### Speed Refill

When collected, sets the player's speed to some specific value, and teleports them to the crystal's center.

### Seeker Refill

When collected, transforms the player into a Player Seeker, similar to the Mirror Temple's interlude between its two halves. 

The Player Seeker of this refill is not related to the vanilla Player Seeker at all in implementation. It is instead an entirely custom component-based modificiation of the vanilla Player entity.

### De-Seeker Field

Kills all seekers inside it, and transforms the player back to their normal form if they are under the effects of the Seeker Refill.

### Overcharge Refill

Keeps all speed after a dash, no matter which direction the dash was.

Keeps all horizontal speed and multiplies it by 1.2x when doing a super, hyper, or wavedash, and consumes the refill.

Transfers all horizontal speed to your new facing direction when performing a reverse super, hyper, or wavedash. 

Removes the dash cooldown and keeps upwards vertical speed greater than the normal 105 px/s when going through an upwards screen transition.

When the `ScugHelper.EnableSillyOverchargeBehavior` flag is set:

- Keeps all vertical speed and multiplies it by 1.2x when doing a wallbounce.

- Multiplies all speed by 1.1x when a dash is performed.

Otherwise:

- Multiplies horizontal speed by 1.1x when a dash is performed.

### Limbo Refill

Disables all collisions with the player from any entities that are not a `Platform`, `Trigger`, `InvisibleBarrier`, or [`RefillField`](#refill-field). Consumed when no input buttons have been pressed or held for at least 0.5 seconds.

### Limbo Barrier

Solid that is only tangible while the player is under the effects of a Limbo Refill.

### Refill Field 

Rectangular field that sets the state of the Midair, Overcharge, or Limbo refills.

### Boost Refill

Multiplies all player speed by a set value (by default, 1.75x).

---

## Other

### Pinball Boosters

Boosters, similar to the red and green boosters from vanilla, that bounce when impacting with a spring, wall, bumper, etc.

These boosters can be given a custom gravity vector and speed.

### Macabre Booster

Red booster that kills you if you don't dash out of it before hitting something.

This booster can also be given a custom gravity vector and speed.

### Cyclers

Invisible entity that moves an attached entity around itself at a given RPM and radius, starting at some given angle.

### Booster Barrier

Rectangular entity that is only solid for the Player while they are in any Booster.

### Gripwalls

Entity that attaches to walls and blocks vertical movement on them, optionally recovering either dashes, stamina, or both.

### Rebound Blocks

Block that rebounds the player when hit, optionally restoring some amount of dashes, and always restoring stamina.

### Brass Berry

Strawberry that is collected when the chapter ends. Stays with the player between deaths and Save & Quit. Sets the `ScugHelper.HasBrassBerry` flag when held.

### Text

See [the page for Text](Text).

### Square Gem

Entity that, when collided with on any of its four sides, bounces the player in a cardinal direction like a Crystal Heart.

### Dashless Crystal Heart

Crystal Heart that is collected when touched by the player.

### Recoil Bumper

Bumper that moves the other direction when it is hit. 

### Acceleration Field

Rectangular field that accelerates any entities within it by a given acceleration vector.

### Tungsten Cube

Extremely heavy holdable that reduces jump height when held.

### Fastfall Block

Breakable block that is broken when fastfalled into.

### Flag-Controlled Temple Eye

Temple eye that is only open when some flag is set.

### Proximity Temple Eye

Temple eye that is only open when the tracked entity is within a certain radius.

### Outline

Customizable display entity meant to mark a rectangular space. Based on the outline seen when crushed by a solid with Invincibility on.

### Entity Barrier

Field that is tangible for some whitelist or blacklist of entity types.

### Extremely Fragile Block

Block that breaks just before being collided with by anything.

### Controllable Falling Block

Falling block that has gravity in the direction it was last climbed.

### Neutralless Ice Wall/Wall Booster

Ice wall, or wall booster, that blocks neutrals on the wall that it's placed on. Respects the current Core mode.

### Fragile Seeker

Seeker that is killed when bounced on.

### Seeker Temple Gate

Temple gate that opens when no seekers are present in the current room.

### Starjump Railing

Railing for the starjump blocks as seen in Chapter 6 as a standalone entity. Attaches to any solids it's placed on.

### Subpixel Kill Field

Killbox that kills the player between a set range of subpixels.

### Moving Seeker Barrier

Seeker barrier that moves sinusoidally back and forth a given line over time.

### Seeker Spikes

Spikes that are only solid for Seekers or the player while under the influence of the [Seeker Refill](#seeker-refill). Kills either when touched.

### Seeker Spinner

Spinner that is only solid for Seekers or the player while under the influence of the [Seeker Refill](#seeker-refill). Kills either when touched.

### Rotating Seeker Spinner

Seeker spinner that moves around a point.

### Track Seeker Spinner 

Seeker spinner that moves along a track.

### Static Moon Block

Moon block that does not vertically oscillate over time.

### Angle Bumper

Bumper that always sends the player at a specific angle.

### Hang Rail

Holdable entity that moves along a track.

### Tightrope

Jumpthru that is only collidable by any entities that are standing on it. Can be ducked through.

### Camera Blocker

Blocks the camera from moving into a specific rectangle. Can be toggled with a flag.

### Debug Wall

Makes a fake foreground/background wall for debug/editor view only.

### Editor Hide Controller

Hides the room the controller is placed in from the editor.

### Flag Clutter Switch

Clutter switch that drives a flag when hit.

### Flag Clutter Block

Clutter block that is driven by a flag.

### Manual/Flag Cassette Block

Cassette block that is driven by a flag or action. Retexturable and recolorable.

### Cassette Flag Controller

Controller that sets certain session flags based on intervals in the cassette block beat index. Does not need cassette blocks in the room to function.

### Custom Kevin Controller

Controller that changes certain things about how Kevins (Crush Blocks) work.

### Outline Spinner

Spinner that only draws its outline. Retexturable.

### Outline Spinner Color Controller

Controller that changes the color of all outline spinners in the room.

### Flag Barrier

Field that is tangible while a certain flag is in a given state.

### Mid-Step Portals

Horizontal portals that teleport any actor that touches them to the other side, in the middle of their `MoveH`, so that they will not collide with solids behind the portal. May hurt performance with many actors or many portals on screen, please be careful.

### Procedurally Generated Tilemaps
See the page for [Procedurally Generated Tilemaps](Lua-API#procedurally-generated-tilemaps).

### Elsewhere Watchtower

Watchtower that first moves the camera to a given position when used.

### Eager Special Session Variable Controller

Flushes the values of all [Special Session Variables](Special-Session-Variables) to the level's Session periodically.

### Flag Switch

Core switch that toggles a flag.

### Refill Crystal

Holdable theo-like crystal that triggers a refill when dashed while holding.

### Holdable Trajectory Controller

Controller that changes the trajectory of all holdables in the current room.

### Arbitrary Angle Spring

Spring that can be set to any angle.

### GPU Spinner

Spinner that uses the GPU to render its outline. Probably more performant than regular spinners. Retexturable.

### Seekable Playback Watchtower

Watchtower that plays a given playback and lets the player scroll through its movement.

### Physical Sand

Deterministic falling sand, similar to a powdertoy game, based on a given texture. Can be tinted. Optionally collidable.

### Raycasted Audio Controller

Makes certain positional audio duck its volume based on occlusion to the top of the player's hitbox.

### Dream Field

Can be dreamdashed into, and jumped or dashed out of at any time. Not solid when not dreamdashing.

### Flag Refill

Refill that sets a flag when collected until the end of the next dash. Retexturable.

### Baked Spinner Controller

Bakes all spinners in the room to a texture.

### Fuck Block

A tile entity that sets the player's state to a specified state every time it's collided with by the player.

Intentionally jank, have fun.

### Jump Through Block

A tile entity that only collides with entities not moving in its facing direction.

### Unforgiving Fire Barrier / Ice Block

Alternates of the vanilla versions that kill upon ANY collision check involving the player with the solid.

### Custom Distortion

Entity that distorts the screen using a given, optionally animated, texture. All texture paths are relative to `Graphics/Atlases/Gameplay/distortions/`.

The underlying HLSL code demonstrates how distortion textures can be authored:
```hlsl
int offsetX = (int) ((offsetPixel.r * 255 - 128) * offsetPixel.b);
int offsetY = (int) ((offsetPixel.g * 255 - 128) * offsetPixel.b);
```

For example, `#8080FF` and `#F00F00` would both do nothing, but `#8180FF` and `#848040` would both shift one pixel to the right.

### Instant Transition Controller

Makes all room transitions instant, including the fade into or out of dark rooms. Unfortunately, does not affect HRT.

### Spear

A replication of the spears from Rain World. Inherits player momentum. Set the `ScugHelper.InfiniteSpears` flag to be given one every frame, or with a cooldown set by the `ScugHelper.InfiniteSpearCooldown` slider.