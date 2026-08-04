# Actions

Actions are a pulse-based, level-global way of encoding highly custom logic in maps.

Actions may be placed anywhere within the map, including filler rooms, and will be alerted from anywhere.

Actions are not part of the ECS system, and calling `Remove()` on them is a no-op.

Each action has a list of groups it is in, and an execution delay. By default, the execution delay is at least one frame. This can be disabled by setting `Immediate` to true, but **be careful when doing this.** Causing a loop with immediate actions will freeze the game.

For example, in order to kill the player after 3 seconds when they jump, you can do:

```
Action - Kill Player
Delay: 3.0
Groups: #PlayerJump, #PlayerWallJump, #PlayerSuperJump, #PlayerSuperWallJump, #PlayerClimbJump
```

Actions can also alert other actions. This is a simple loop that plays a sound every second:
```
Action - Forward
Delay: 1.0
Groups: SecondLoop, #InitActions
Targets: SecondLoop

Action - Play Sound
Delay: 0.0
Groups: SecondLoop
Path: event:/game/general/thing_booped
```

---

## Notice

Actions are complex and may be difficult to master.

A lot of the power of Actions comes from either FrostHelper session expression actions, or the Lua action, depending on the wills of the map creator using them.

The Lua action is generally cleaner and more powerful, but may be difficult to use if you don't know Lua. FrostHelper session expression actions are included for a simpler interface. Both are equivalent in their capabilities when used well.

Use Actions responsibly.

---

## Builtin Action Groups

Actions have a set of builtin groups that fire when certain events happen in the game.

Builtin action groups cannot be alerted manually. If an entity is configured to do so, the level will fail to load.

The following action groups exist: 

- `#BerryCollect` - Alerted when a strawberry is collected.
- `#CassetteBlock0` - Alerted when blue cassette blocks become tangible.
- `#CassetteBlock1` - Alerted when red cassette blocks become tangible.
- `#CassetteBlock2` - Alerted when yellow cassette blocks become tangible.
- `#CassetteBlock3` - Alerted when green cassette blocks become tangible.
- `#PlayerAirborne` - Alerted when the player leaves the ground.
- `#PlayerLand` - Alerted when the player touches the ground.
- `#PlayerDie` - Alerted when the player dies.
- `#PlayerDash` - Alerted when the player dashes.
- `#PlayerGrab` - Alerted when the player grabs.
- `#PlayerClimbJump` - Alerted when the player performs a climb jump.
- `#PlayerSuperWallJump` - Alerted when the player performs a wallbounce.
- `#PlayerSuperJump` - Alerted when the player performs a super or hyper.
- `#PlayerWallJump` - Alerted when the player does a walljump.
- `#PlayerJump` - Alerted when the player jumps.
- `#PlayerSideflip` - Alerted when the player performs a [sideflip](Misc#sideflipping).
- `#SeekerDie` - Alerted when a seeker dies.
- `#InitActions` - Alerted when actions are initialized. This is only called once when the level loads. 
- `#LoadLevel` - Alerted when a new room is loaded, be it by respawning, entering a new room, or from the map.
- `#Tick` - Alerted every update tick.
- `#DashSwitchHit` - Alerted when a dash switch is hit. Also see [Action Dash Switches](#action-dash-switch).
- `#TouchSwitchActivated` - Alerted when a touch switch is activated.
- `#TouchSwitchFinished` - Alerted when all touch switches in a room are activated.
- `#TorchLit` - Alerted when a torch (as seen in the Mirror Temple) is activated.
- `#PlayerBounce` - Alerted when the player bounces.
- `#PlayerSuperBounce` - Alerted when the player does a 'super bounce'. Springs do this, for example.
- `#PlayerPointBounce` - Alerted when the player does a 'point bounce'. Pufferfish do this, for example.
- `#PlayerPickup` - Alerted when the player picks up a holdable.
- `#PlayerDrop` - Alerted when the player drops a holdable.
- `#PlayerThrow` - Alerted when the player throws a holdable.
- `#PlayerRebound` - Alerted when the player rebounds off of a surface.
- `#PlayerReflectBounce` - Alerted when the player reflects off of a surface.
- `#JellyfishFizzle` - Alerted when a jellyfish gets fizzled by a Seeker Barrier.

---

## Entities and Triggers

### Action Gate

[Gate](Entities#gates) that alerts a set of action groups when crossed. 

### Action Dash Switch

Dash switch that activates a set of action groups when triggered. Will not trigger temple gates that are set to "Nearest Dash Switch".

### Action Temple Gate

Temple gate that opens on and closes on the alerting of two different sets of action groups. 

### Action Listener Controller

Controller that performs a player collision at some position in the room it is placed in when an action group is alerted. 

### Action - Forward

When alerted, alerts a set of action groups.

### Action - Kill Player

When alerted, kills the player.

### Action - Give Key

When alerted, spawns a Key entity on top of the player. The Key entity will have a randomized ID.

### Action - End Level

When alerted, end the level. See: the [Level End Trigger](Triggers#level-end-trigger).

### Action - Set Player Inventory

When alerted, sets the player's max dash count, backpack state, and whether or not they refill their dash on the ground.

### Action - Pause Game

When alerted, forcibly pause the game.

### Action - Play Sound

When alerted, play some sound. The event path to any given sound can be found in Everest's Sound Test.

### Action - Freezeframe

When alerted, freeze the game for a given amount of frames.

### Action - Set Player State

When alerted, set the player's state machine state to a given value.

### Action - Snowball

When alerted, send a singular snowball at the player. This snowball will not respawn.

### Action - Lightning Strike

When alerted, play a lightning strike at a given position.

### Action - Flag Listener

When a given flag turns to a specified state, alerts a set of action groups.

### Action - Sandboxed Lua

See the page for the [Lua API](Lua API).

### Global Trigger Action Listener

When placed atop a trigger, transforms that trigger into a global listener on the given set of action groups. The trigger will be considered as containing the player for one instant when any of the given action groups are alerted. Note that this may be unstable and/or crash for some triggers.

### Global Entity Action Listener

When placed atop an entity, transforms that entity into a global listener on the given set of action groups. The entity will be considered as touching the player for one instant when any of the given action groups are alerted. Note that this may be unstable and/or crash for some entities.

### Global Trigger Flag Listener

Not directly related to Actions, but can be placed anywhere in the level. When placed atop a trigger, transforms that trigger into a global listener on the set flag. The trigger will be considered as containing the player when the given flag is true. Note that this may be unstable and/or crash for some triggers.

### Entity Globalizer
Not directly related to Actions, but can be placed anywhere in the level. When placed atop an entity, transforms that entity into a global controller across the entire level. All rooms will be considered as containing the given entity, and it will not be removed or reloaded until the level ends or is fully reloaded. Note that this may be unstable and/or crash for some entities.

---

The following actions require [FrostHelper](https://github.com/JaThePlayer/FrostHelper/wiki) to be installed.

### Action - Session Expression

When alerted, set some Flag, Counter, or Slider to the value of a given Session Expression.

### Action - Session Expression Condition

When alerted, if the given Session Expression is true or truthy, alerts a set of action groups.

### Action - Session Expression Listener

When a given Session Expression becomes true, alerts a set of action groups.