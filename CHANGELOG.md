# KittsCEventSystem Changelog

## Version 0.2.0-beta4
- Fixed `Version` - Fixed version string.
- 
## Version 0.2.0-beta3
- Fixed `PlayersRequired` - Forgot to actually add the code back.

## Version 0.2.0-beta2
- Added `PlayersRequired` - Added back for personal purposes.

## Version 0.2.0-beta1
- Added `CanQueue` - Condition check for if CEvent can be queued.
- Added `CanStart` - Condition check for if CEvent can start.
- Added `CannotQueueReason` - Reason for why CEvent did not queue.
- Added `CannotStartReason` - Reason for why CEvent did not start.
- Added `ClearPlayerItems` - Removes all items from multiple players.
- Added `GetAlivePlayers` - Retrieves all alive players.
- Added `GetPlayersByRole` - Retrieves all players with a specific role.
- Added `GiveItemToPlayers` - Gives an item to multiple players.
- Added `HealPlayers` - Heals multiple players.
- Added `KillPlayers` - Kills multiple players.
- Added `LockZone` - Locks all doors in a specific facility zone.
- Added `SetGodMode` - Enables or disables god mode for multiple players.
- Added `SetMaxAmmo` - Sets maximum ammo for multiple players.
- Added `SetPlayers` - Sets the health of multiple players.
- Added `UnlockZone` - Unlocks all doors in a specific facility zone.
- Updated `Dependencies` - Updated to the pre-release dependencies.
- Removed `PlayersRequired` - Moved to a function condition.

## Version 0.1.5
- Updated `Dependencies` - Updated to the latest dependencies.
- Fixed `Nuke Run Config Example` - Fixed a bug where config example was always enabled.
- Fixed `EventStart` - Fixed a bug where events would not start.

## Version 0.1.4
- Updated `Dependencies` - Updated to the latest dependencies.
- Removed `IsEnabled` - Removed the `IsEnabled` field from the config.

## Version 0.1.3
- Updated `.csproj`

## Version 0.1.2
- Updated `Dependencies` - Updated to the latest dependencies.

## Version 0.1.1
- Added `NuGet Package` - Can now use the NuGet package.
