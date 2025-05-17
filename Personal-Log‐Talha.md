Week 1 (12–13 April 2025):
🧠 Planning Phase

Created initial game concept and feature set.

Defined team roles and responsibilities.

Decided on core libraries and tools: LibGDX, Box2D, Scene2D, Tiled, and Firebase for storage and backend if needed.

Week 2 (19–20 April 2025):
 No Meeting This Week
 Progress Made:

Tiled map designed and imported into the project.

Basic Box2D-based player character (a droid) implemented.

Created AnimationHandler class to manage character animations dynamically.

Week 3 (26–27 April 2025):
 Map and Character Work

Enhanced Tiled map system: added collision objects and metadata for interactive tiles.

Improved character controller and refined Box2D body properties.

Added support for directional movement and animation transitions.

Week 4 (3–4 May 2025):
 Scenes and UI Menus

Built main menu, pause screen, and game over screen using Scene2D.

Implemented navigation logic between scenes with transition effects.

Refactored screen management to use a central ScreenController.

Week 5 (10–11 May 2025):
 Save/Load System Begins

Developed JSON-based serialization system for player progress, position, and collected items.

Implemented basic file I/O system using LibGDX's Json class.

Created player state object and tested save/load across game sessions.

Week 6 (12–14 May 2025):
 Mini-Game Integration & Save/Load Expansion

Integrated two mini-games into the main game loop with condition-based unlocking.

Expanded save/load system to support multiple save slots and game flags.

Addressed edge cases in loading mid-animation or during scene transitions.

Week 7 (17–18 May 2025):
 Scene2D Polishing

Enhanced Scene2D UI with custom skins, sounds, and button effects.

Introduced in-game notifications and interactive dialogue boxes.

Improved responsiveness for different screen sizes using Table layout and dynamic scaling.

Week 8 (21–22 May 2025):
 Bug Fixes & Optimization

Refined Box2D body updates to prevent desync with Scene2D actors.

Added visual feedback for interaction zones and collisions.

Conducted performance profiling and reduced draw calls.