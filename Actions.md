# Actions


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

Action cannot alert builtin action groups, and will error on level load if configured to.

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