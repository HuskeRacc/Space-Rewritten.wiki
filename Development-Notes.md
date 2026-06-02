# Development Notes

This page tracks rough development direction, design thoughts, and project decisions for **Space Rewritten**.

**Space Rewritten** is a personal Unity prototype originally started around 2019 and later revived in Unity 6.

The current focus is not full polish. The goal is to make the existing systems cleaner, more playable, and more connected.

---

## Current Direction

The project is being developed around a small ship survival loop.

The player should:

- Maintain the ship
- Use the drone to gather materials
- Process materials into useful resources
- Manage oxygen, fuel, hunger, and fatigue
- Respond to system failures
- Repair damaged parts
- Build enough thruster fuel to escape to a station

---

## Design Priorities

### Make Systems Physical Where Possible

The game is more interesting when the player has to move around the ship rather than handle everything from a single menu.

Examples:

- Physically refuelling the generator with a canister
- Going to the repair terminal to check drone damage
- Moving between the helm, fabricator, and engine room
- Responding to power or oxygen problems in the engine area

---

### Avoid Turning the Game Into Only Menus

Screens are useful, but the player should not spend the whole game standing still in UI.

The ship layout should encourage movement between different rooms.

---

### Keep the Ship Readable

Each room should have a clear purpose.

| Area | Purpose |
|---|---|
| Helm | Planning, navigation, and drone control |
| Mid Room | Fabrication, crafting, and utility |
| Engine Room | Generator, oxygen, fuel, and emergency systems |
| Repair Area | Drone status and repairs |

---

### Use Humour and Personality

The ship has basic posters and warning signs. These help the project feel less sterile and give the ship some personality.

The tone can be rough, sarcastic, and slightly desperate.

---

## Recent Focus

Recent development has focused on:

- Unity 6.4 upgrade and compatibility fixes
- New Input System migration
- Project folder cleanup
- GitHub README and license cleanup
- Power and lighting behaviour
- Emergency lights
- Terminal interaction refactor
- Live terminal preview displays
- Contextual terminal preview colours
- Level and model cleanup

---

## Known Weaknesses

Current weak points:

- The gameplay loop exists but is not very fun yet
- Many systems are functional but rough
- UI presentation is still basic
- Some old code needs refactoring
- Some models are old or poorly optimised
- The player goal needs to be clearer
- Drone gameplay could be more active and decision-driven

---

## Ideas To Explore

### Destination / Launch Screen

Add a clearer escape objective.

Possible displayed information:

| Field | Example |
|---|---|
| Destination | Local Station |
| Required Thruster Fuel | 100 |
| Current Thruster Fuel | 42 |
| Launch Status | Not Ready |

This would give the player a visible long-term goal.

---

### Better Drone Missions

Instead of only passive mining modes, the drone could be sent to different areas.

| Area | Risk | Reward |
|---|---|---|
| Nearby Debris | Low | Common Satonium |
| Fuel Wreckage | Medium | More Fuelium |
| Engine Fragment | High | Chance of Thrustium |

This would make the drone feel more like a risky expedition tool rather than a passive material generator.

---

### More Physical Repairs

Ship errors should create movement and urgency.

Possible repair tasks:

- Reset breaker
- Replace fuse
- Restart oxygen generator
- Repair drone part
- Clear generator fault
- Restore solar array

---

### Better Feedback

Improve the way the ship communicates problems to the player.

Possible improvements:

- Warning lights
- Audio cues
- Terminal colours
- Screen flicker
- Emergency ambience
- Status messages
- Clearer repair prompts

---

## Development Rule

A useful rule for future work:

> One visual or model improvement, then one gameplay improvement.

This helps avoid getting stuck only polishing models while the gameplay loop remains weak.