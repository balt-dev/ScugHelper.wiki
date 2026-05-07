# Special Session Variables

ScugHelper sets some session variables every frame to expose certain level variables to custom logic. At the time of writing, these variables are read-only, but this may change in an update.

- `ScugHelper.PlayerX` (Slider) - Tracks the player's current X position.
- `ScugHelper.PlayerY` (Slider) - Tracks the player's current Y position.
- `ScugHelper.PlayerSpeedX` (Slider) - Tracks the player's current X speed.
- `ScugHelper.PlayerSpeedY` (Slider) - Tracks the player's current Y speed.
- `ScugHelper.PlayerSubpixelX` (Slider) - Tracks the player's current X subpixel.
- `ScugHelper.PlayerSubpixelY` (Slider) - Tracks the player's current Y subpixel.
- `ScugHelper.PlayerStamina` (Slider) - Tracks the player's current stamina.
- `ScugHelper.PlayerDashes` (Counter) - Tracks the player's current amount of dashes.
- `ScugHelper.PlayerState` (Counter) - Tracks the player's current state.
- `ScugHelper.LevelX` (Counter) - Tracks the X position of the room the player is currently in.
- `ScugHelper.LevelY` (Counter) - Tracks the Y position of the room the player is currently in.
- `ScugHelper.LevelWidth` (Counter) - Tracks the pixel width of the room the player is currently in.
- `ScugHelper.LevelHeight` (Counter) - Tracks the pixel height of the room the player is currently in.
- `ScugHelper.PlayerDead` (Flag) - Tracks whether the player is currently dead.
- `ScugHelper.PlayerOnGround` (Flag)  - Tracks whether the player is currently on the ground.
- `ScugHelper.PlayerOnSafeGround` (Flag)  - Tracks whether the player is currently on safe ground.
- `ScugHelper.PlayerDashAttacking` (Flag)  - Tracks whether the player is currently dash attacking.
- `ScugHelper.IsPlayerSeeker` (Flag)  - Tracks whether the player is currently under the effects of a [Seeker Refill](Entities#seeker-refill).
- `ScugHelper.HasMidair` (Flag) - Tracks whether the player is currently under the effects of a [Midair Refill](Entities#midair-refill).
- `ScugHelper.HasOvercharge` (Flag) - Tracks whether the player is currently under the effects of an [Overcharge Refill](Entities#overcharge-refill).
- `ScugHelper.InLimbo` (Flag) - Tracks whether the player is currently under the effects of a [Limbo Refill](Entities#limbo-refill).