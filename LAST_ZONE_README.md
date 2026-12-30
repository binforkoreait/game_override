# LAST ZONE — Unity remake

Unity 6.3 LTS (6000.3.11f1). This version was independently implemented in C# using the published project description rather than the original C++ code.

## Start
1. Open the project in Unity.
2. Open Assets/Scenes/LastZone.unity (or use Last Zone > Open Game Scene).
3. Press Play, then Start Game or Enter.

## Controls
- WASD: move
- Mouse: aim
- Left mouse button: shoot (hold for automatic fire)
- ESC: pause / resume
- R: restart

## Rules
- Health starts at 5 and carries between waves.
- Waves contain 10, 15 and 20 infected, totaling 45.
- Victory after 45 kills; defeat at 0 HP.
- LEFT includes infected that have not yet spawned.
- A 3-second break separates waves. Contact damage has a short invulnerability period.

## Source layout
- LastZoneGame: game states, wave spawning, projectile hits, score, sound.
- PlayerController: movement, aim, shooting, health.
- ZombieController: enemy movement and separation.
- Projectile: bullet travel and lifetime.
- LastZoneHUD: title, HUD, pause and result screens.
- ArenaArt: original procedural pixel-art graphics.
- LastZoneSetup: editor scene utilities.

Artwork and sound effects are generated in Unity at runtime; no external assets or music are needed.

## Verification
Runtime and editor C# scripts were compiled against the project's Unity 6.3 assemblies. Unity editor batch startup was blocked by the execution environment, so Play-mode testing still needs to be performed in the normal Unity editor.
