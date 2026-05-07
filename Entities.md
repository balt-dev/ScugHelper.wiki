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
### Grounded Refill
### Hiccup Refill
### Midair Refill
### Freeze Refill
### Speed Refill
### Seeker Refill
### De-Seeker Field
### Overcharge Refill
### Limbo Refill
### Limbo Field
### Refill Field 

---

## Other

### Pinball Boosters
### Cyclers
### Booster Fields
### Gripwalls
### Rebound Blocks
### Brass Berry
### Text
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
