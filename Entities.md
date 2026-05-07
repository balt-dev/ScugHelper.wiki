# Entitites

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
Multiplies horizontal speed by 1.1x when a dash is performed.
Keeps all horizontal speed and multiplies it by 1.2x when doing a super, hyper, or wavedash, and consumes the refill.

### Limbo Refill

Disables all collisions with the player from any entities that are not a `Platform`, `Trigger`, `InvisibleBarrier`, or [`RefillField`](#refill-field). Consumed when no input buttons have been pressed or held for at least 0.5 seconds.

### Limbo Field

Solid that is only tangible while the player is under the effects of a Limbo Refill.

### Refill Field 

Rectangular field that sets the state of the Midair, Overcharge, or Limbo refills.

---

## Other

### Pinball Boosters

Boosters, similar to the red and green boosters from vanilla, that bounce when impacting with a spring, wall, bumper, etc.

These boosters can be given a custom gravity vector and speed.

### Cyclers

Invisible entity that moves an attached entity around itself at a given RPM and radius, starting at some given angle.

### Booster Field

Rectangular entity that is only solid for the Player while they are in any Booster.

### Gripwalls
### Rebound Blocks
### Brass Berry
### Text

See [the page for Text](Text).

### Square Gem
### Dashless Crystal Heart
### Recoil Bumper
### Acceleration Field
### Tungsten Cube
### Fastfall Block
### Flag-Controlled Temple Eye
### Outline
### Entity Field
### Extremely Fragile Block
### Controllable Falling Block
### Neutralless Ice Wall/Wall Booster
### Flag Gate
### Fragile Seeker
### Seeker Temple Gate
### Starjump Railing
### Subpixel Kill Field
### Seeker Spinner
### Seeker Spikes
### Moving Seeker Barrier
### Moving Jellyfish Barrier
### Rotating Seeker Spinner
### Track Seeker Spinner 
### Static Floaty Space Block
### Angle Bumper
### Hang Rail
