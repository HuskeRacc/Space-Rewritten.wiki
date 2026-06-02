# Terminal Screens

Terminal screens are the main way the player interacts with ship systems.

The ship uses physical 3D terminals placed around the interior. Each terminal has a small in-world preview display and can be interacted with to open a larger 2D menu.

## Current Terminal Types

| Terminal | Purpose |
|---|---|
| Helm | Navigation, drone control, and escape progression |
| Shop / Fabricator | Material bank, crafting, and resource conversion |
| Systems | Ship power, oxygen, fuel, and system status |
| Solar | Solar array and ship battery status |
| Repair Bay | Drone part condition and repair status |

## Hybrid Terminal System

The project uses a hybrid terminal design:

1. The physical terminal shows a small live preview.
2. The player presses interact.
3. A full UI panel opens.
4. Player movement is paused while using the terminal.
5. Closing the panel returns control to the player.

## Terminal Preview System

Each terminal preview can show live ship data.

Examples:

```text
SHIP SYSTEMS
PWR: ON  OXY: ON
O2: 92%
FUEL: 64%
[E] OPEN