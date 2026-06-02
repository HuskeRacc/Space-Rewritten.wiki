Development Notes

This page tracks rough development direction, design thoughts, and project decisions for Space Rewritten.

Space Rewritten is a personal Unity prototype originally started around 2019 and later revived in Unity 6.

The current focus is not full polish. The goal is to make the existing systems cleaner, more playable, and more connected.

Current Direction

The project is being developed around a small ship survival loop.

The player should maintain the ship, use the drone to gather materials, process those materials into useful resources, manage oxygen, fuel, hunger, and fatigue, respond to system failures, repair damaged parts, and eventually build enough thruster fuel to escape to a station.

Design Priorities
Make systems physical where possible

The game is more interesting when the player has to move around the ship.

Examples include physically refuelling the generator with a canister, going to the repair terminal to check drone damage, moving between the helm, fabricator, and engine room, and responding to power or oxygen problems in the engine area.

Avoid turning the game into only menus

Screens are useful, but the player should not spend the whole game standing still in UI.

The ship layout should encourage movement between different rooms.

Keep the ship readable

Each room should have a clear purpose.

The helm should be used for planning, navigation, and drone control.

The mid room should be used for fabrication, crafting, and utility.

The engine room should be used for the generator, oxygen, fuel, and emergency systems.

The repair area should be used for drone status and repairs.

Use humour and personality

The ship has basic posters and warning signs. These help the project feel less sterile and give the ship some personality.

The tone can be rough, sarcastic, and slightly desperate.

Recent Focus

Recent development has focused on Unity 6.4 upgrade and compatibility fixes, the new Input System migration, project folder cleanup, GitHub README and license cleanup, power and lighting behaviour, emergency lights, terminal interaction refactor, live terminal preview displays, contextual terminal preview colours, and level/model cleanup.

Known Weaknesses

The gameplay loop exists but is not very fun yet.

Many systems are functional but rough.

UI presentation is still basic.

Some old code needs refactoring.

Some models are old or poorly optimised.

The player goal needs to be clearer.

Drone gameplay could be more active and decision-driven.

Ideas To Explore
Destination / Launch Screen

Add a clearer escape objective.

Possible displayed information:

Destination: Local Station
Required Thruster Fuel: 100
Current Thruster Fuel: 42
Launch Status: Not Ready

This would give the player a visible long-term goal.

Better Drone Missions

Instead of only passive mining modes, the drone could be sent to different areas.

Possible areas:

Nearby Debris: low risk, common Satonium
Fuel Wreckage: medium risk, more Fuelium
Engine Fragment: high risk, chance of Thrustium
More Physical Repairs

Ship errors should create movement and urgency.

Possible repair tasks:

Reset breaker
Replace fuse
Restart oxygen generator
Repair drone part
Clear generator fault
Restore solar array
Better Feedback

Improve warning lights, audio cues, terminal colours, screen flicker, emergency ambience, and status messages.

Development Rule

One useful rule for future work:

One visual or model improvement, then one gameplay improvement.

This helps avoid getting stuck only polishing models while the gameplay loop remains weak.