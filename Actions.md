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
- `#PlayerSideflip` - Alerted when the player performs a [sideflip](Sideflipping).
- `#SeekerDie` - Alerted when a seeker dies.
- `#InitActions` - Alerted when actions are initialized. This is only called once when the level loads. 
- `#LoadLevel` - Alerted when a new room is loaded, be it by respawning, entering a new room, or from the map.
- `#Tick` - Alerted every update tick.
- `#DashSwitchHit` - Alerted when a dash switch is hit. Also see [Action Dash Switches](#action-dash-switch).
- `#TouchSwitchActivated` - Alerted when a touch switch is activated.
- `#TouchSwitchFinished` - Alerted when all touch switches in a room are activated.
- `#TorchLit` - Alerted when a torch (as seen in the Mirror Temple) is activated.

---

## Entities and Triggers

### Action Gate

[Gate](Entities#gates) that alerts a set of action groups when crossed. 

### Action Dash Switch
### Action Temple Gate
### Action Listener Controller
### Action - Forward
### Action - Kill Player
### Action - Session Expression
### Action - Session Expression Condition
### Action - Session Expression Listener
### Action - Give Key
### Action - End Level
### Action - Set Player Inventory
### Action - Pause Game
### Action - Play Sound
### Action - Freezeframe
### Action - Set Player State
### Action - Snowball