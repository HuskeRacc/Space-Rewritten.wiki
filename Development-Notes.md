
## Development Notes

```markdown
# Development Notes

This page tracks rough development direction, design thoughts, and project decisions.

Space Rewritten is a personal Unity prototype originally started around 2019 and later revived in Unity 6.

The current focus is not full polish. The goal is to make the existing systems cleaner, more playable, and more connected.

## Current Direction

The project is being developed around a small ship survival loop:

1. Maintain the ship.
2. Use the drone to gather materials.
3. Process materials into useful resources.
4. Keep oxygen, fuel, hunger, and fatigue under control.
5. Repair problems when systems fail.
6. Build enough thruster fuel to escape to a station.

## Design Priorities

### Make systems physical where possible

The game is more interesting when the player has to move around the ship.

Examples:

- Physically refuelling the generator with a canister
- Going to the repair terminal to check drone damage
- Moving between helm, fabricator, and engine room
- Responding to power or oxygen problems in the engine area

### Avoid turning the game into only menus

Screens are useful, but the player should not spend the whole game standing still in UI.

The ship layout should encourage movement between different rooms.

### Keep the ship readable

Each room should have a clear purpose:

| Area | Purpose |
|---|---|
| Helm | Planning, navigation, drone control |
| Mid Room | Fabrication, crafting, utility |
| Engine Room | Generator, oxygen, fuel, emergency systems |
| Repair Area | Drone status and repairs |

### Use humour and personality

The ship has basic posters and warning signs. These help the project feel less sterile and give the ship some personality.

The tone can be rough, sarcastic, and slightly desperate.

## Recent Focus

Recent development has focused on:

- Unity 6.4 upgrade and compatibility fixes
- New Input System migration
- Project folder cleanup
- GitHub README/license cleanup
- Power and lighting behaviour
- Emergency lights
- Terminal interaction refactor
- Live terminal preview displays
- Contextual terminal preview colours
- Level and model cleanup

## Known Weaknesses

- The gameplay loop exists but is not very fun yet
- Many systems are functional but rough
- UI presentation is still basic
- Some old code needs refactoring
- Some models are old or poorly optimised
- The player goal needs to be clearer
- Drone gameplay could be more active and decision-driven

## Ideas To Explore

### Destination / Launch Screen

Add a clearer escape objective:

```text
Destination: Local Station
Required Thruster Fuel: 100
Current Thruster Fuel: 42
Launch Status: Not Ready