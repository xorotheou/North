# NORTH & SOUTH — Native Android game
## AI Studio master development specification V5.0 (repository edition)

### 1. Primary directive
Act as a professional AAA mobile game development studio with expertise in Android, Kotlin, 3D rendering, historical strategy, military simulation, AI, animation, UX and optimisation. Build a complete playable native Android remake of the 1989 Atari ST North & South by Infogrames. Original gameplay; modern photorealistic graphics; native Android performance. The original Atari ST is the mechanical reference and the eight concept images are the artistic reference. Implement the actual application, not a plan, website, WebView, static screenshot demo or disconnected minigames. Deliver an Android Studio project capable of building an APK and Android App Bundle. Use original or appropriately licensed assets; obtain necessary IP permissions before distribution.

### 2. Technology
Use Kotlin, native Android SDK, Gradle, Jetpack Compose for suitable menus, libGDX or a compatible native 3D framework, hardware-accelerated OpenGL ES or supported backend, PBR where practical, GLB/glTF, skeletal animation, deterministic simulation, persistent local storage and native audio. First compile and execute a minimal native 3D scene. If a framework or extension fails compatibility, select a compatible native alternative and document why. Do not implement the whole 3D engine in ordinary Compose components. Separate simulation, rendering, UI, input, audio and assets. Single player is entirely offline; no generative AI API at runtime.

### 3. Visual references
Inspect all eight images: main menu, campaign setup, strategic map, battlefield, fort assault, train interception, gameplay concept board and complete UI concept board. Preserve photorealistic environments, historical characters, aged-brass/gold borders, dark panels, serif typography, cinematic lighting, realistic terrain, faction identification, landscape orientation and touchscreen control placement. Reconstruct interactive scenes; never substitute a screenshot for gameplay. All units, objects and buttons must work independently. Verified original mechanics take precedence over illustrative screenshot details.

### 4. Android presentation
Landscape-first smartphones and tablets; responsive aspect ratios, cutouts, safe areas, UI scaling, multitouch, virtual joysticks, gamepads, haptics, back navigation, suspend/resume and autosave. No keyboard required. Prevent UI gestures from leaking into gameplay. Keep touch controls responsive independent of rendering speed.

### 5. Art direction
Photorealistic nineteenth-century America: human anatomy and faces, authentic uniforms, fabric, leather, wood, brass, iron, stone, realistic horses, trains, carriages, cannons, forts, ships, camps, towns, rivers, mountains, forests and farms. Dynamic lighting, shadows, smoke, dust, fog, realistic water, vegetation and skeletal animation. A living historical military diorama with excellent gameplay readability. No cartoon/low-poly aesthetic, generic primitive characters or modern equipment. Clearly identify temporary assets; never claim they are finished photorealistic models.

### 6. Main menu
Cinematic commanders overlooking military camps, soldiers, horses, campfires, steam trains, flags, smoke and moving clouds. Main choices: New Campaign, Continue, Game Modes, Multiplayer, Historical Museum, Editors and Modding, 3D Asset Library, Settings, Credits. Group secondary features into submenus. Mark unfinished features unavailable; never fake functionality.

### 7. Game modes
Classic: preserve original strategic map, topology, starting scenarios, army sizes, movement restrictions, army merging, combat, railway economy, fort and train missions, reinforcement, random events and victory rules. No expanded mechanics in Classic.
Expanded: independently configurable supply, morale, fatigue, naval and siege warfare, territory development, railway construction/repair/sabotage, recruitment, additional units, political and seasonal events, persistent environmental damage, alternative objectives.
Additional modes: custom battle, standalone fort and train missions, naval/siege battles, sandbox, spectator, automatic encounter resolution, local multiplayer; online multiplayer later.

### 8. Campaign setup
Union or Confederacy; 1861, 1862, 1863, 1864; difficulty; Classic or Expanded; human or AI; optional random events; arcade or automatic resolution. Use realistic faction portraits and historical illustrations. Verify scenario layouts, starting armies and difficulty hierarchy against original Atari ST documentation.

### 9. Living strategic map
Photorealistic miniature eastern USA with the original simplified territory topology, boundaries, mountains, rivers, forest, farms, towns, railway tracks/stations, bridges, ports, fortifications and camps. Animated military miniatures rather than flat icons; marching armies, moving trains and ships, horses, smoke, flowing water, flags, cloud shadows and weather. Ambient animation must not change rules. Blue Union borders, red or muted grey Confederate borders and neutral unoccupied regions. Pinch zoom, drag pan, limited rotation, double-tap focus and instant overview/reset. Whole board readily accessible.
HUD: faction, date, turn, gold, selected army and composition, legal moves, territory and railway info, minimap, End Turn. Map dominates.

### 10. Strategic engine
Turn-based central persistent state. Territory data: stable ID, name, owner, neighbours, armies, rail connections, fort status, terrain, port and event eligibility. Implement army selection, legal moves, territory capture, army merging, encounters, fort assault, retreat, reinforcements, railway control, economy, events, win/loss. Reject illegal moves and inconsistent state. Model pending encounters explicitly and apply their results exactly once.

### 11. Army management
Reference standard army 6 infantry, 3 cavalry, 1 cannon; maximum reinforced 18 infantry, 9 cavalry, 3 cannons. Verify against original. Every soldier, rider and cannon is an individual gameplay entity; do not depict hundreds of decorative units as six soldiers. Implement merging, reinforcement, capacity, overflow, casualties, retreat, destruction. Survivors return to campaign; casualties remain lost.

### 12. Real-time battlefield
Compact original-style battle layout, elevated orthographic camera with both armies visible simultaneously, opposing left/right starting positions. Realistic infantry, cavalry, artillery. Terrain: grasslands, farms, woodland, rivers/bridges, ravines, mountain passes, marshes, railway corridors and settlement outskirts. No giant Total War-style battlefield. Maintain readability.

### 13. Touch combat
Left virtual directional joystick for current unit class, right attack button, bottom-centre INF/CAV/ART selectors, immediate switching. Artillery hold to charge, release to fire, power gauge. Pause, retreat, formation adjustment where appropriate, camera reset. Adjustable position, size, transparency, left-handed layout. Preserve original joystick controls, not modern RTS drag-selection in Classic.

### 14. Infantry
Authentic characters; idle, march, run, turn, aim, fire, reload, formation, retreat, defeat and victory animations. Original movement and firing patterns; smoke, recoil and audio. Expanded-only cover, suppression, morale, fatigue and extra infantry classes.

### 15. Cavalry
Realistic horses and riders: trot, gallop, turn, charge, sword attack, formation and narrow-crossing changes, retreat and defeat. Preserve original forward charge and return behaviour; not freely controlled infantry.

### 16. Artillery
Period cannons with spoked wheels, metal barrels, carriages and crew animations. Loading, recoil, trajectories, smoke, impacts and explosions. Original movement restrictions, charge-and-release firing, limited ammunition, power display, withdrawal and appropriate bridge destruction. Verify original ammunition allowance (nine-shot reference) and reinforced artillery rules.

### 17. Battlefield generation
Deterministic procedural visual variations by terrain, vegetation, lighting, weather, materials, settlements and season. Classic preserves original topology, obstacle positions and balance; Expanded permits strategically distinct terrain.

### 18. Destruction
Broken fences, bridges, buildings, craters, vegetation, smoke, debris and fort damage. Separate cosmetic from gameplay-relevant damage. Classic uses only original destruction rules. Expanded can persist damage between battles.

### 19. Fort assault
Real playable 2.5D side-scrolling arcade scene in a 3D wooden fort: palisades, towers, barracks, walkways, ladders, gates, barrels/crates, guards and flags. One controllable soldier, run/jump/climb/attack, obstacles, timer and original capture objective. Touch controls. Success/failure affect the campaign under verified original rules. Not FPS or a cinematic.

### 20. Train interception
Real playable 2.5D side-scrolling moving steam train, realistic locomotive, tender/carriages, wheels/connecting rods, smoke, steam, guards and scrolling fields/forests/bridges. Board, run across roofs, jump gaps, climb, avoid obstacles, fight guards, reach verified original objective within timer. Success changes railway revenue; failure follows original consequences. Preserve asymmetric defender controls where applicable.

### 21. Railway economy
Rail ownership, connected towns/routes, gold transportation, revenue, animated trains, interception, reinforcement acquisition and legal deployment. Verify five-gold-bag reinforcement threshold; no unrelated resource production in Classic. Expanded may build, repair, sabotage rails, transport supplies and develop infrastructure.

### 22. Random events
Original optional thunderstorms, frontier disturbances, southern border incidents, overseas reinforcements. Verify frequencies, probabilities, locations and effects. Configurable event definitions; respectful depiction of historical communities without racial caricatures.

### 23. Expanded strategy
Separate opt-in modules disabled in Classic: supply connectivity, logistics, military isolation and reinforcement restrictions; morale/confidence/fatigue/panic/retreat/surrender; infrastructure/rail upgrades/installations/economic investment/recruitment capacity/defences; leadership, political developments, foreign intervention, diplomacy and instability.

### 24. Naval warfare
Expanded-only. Period steamships, transports, gunboats, ironclads and sailing vessels; compact tactical naval combat, ports, blockades, coastal attacks, transport and overseas reinforcement.

### 25. Siege warfare
Expanded-only. Fort strength, defensive and siege artillery, fort damage, supply exhaustion, assaults, defensive positions and siege duration. Detailed fortress environments and accessible mechanics.

### 26. Weather
Rain, thunder, fog, snow, wind, cloud motion, seasons, sunrise/sunset and day/night. Classic effects cosmetic except verified original event rules. Expanded can affect visibility, movement, supplies and terrain access.

### 27. AI
Separate strategic, infantry, cavalry, artillery, fort, train, naval and siege controllers. Strategic planning evaluates relative strength, territories, rails, income, reinforcement, vulnerability, threats, movement and victory. Tactical AI understands formation, obstacles, ammunition, charge and retreat. Difficulty changes planning/reaction/decision quality, not secret resources, impossible movement or unlimited ammo. No external AI required.

### 28. Cinematic transitions
Skippable menu-to-map, map-to-battle/fort/train, return-to-map transitions. Descend visually from miniature map into battlefield using separate optimised scenes.

### 29. Replays
Record initial state, commands, seeds and relevant events; reconstruct battle with overhead, infantry, cavalry, artillery, cinematic, free and slow-motion cameras. Playback controls and timeline navigation. Never mutate campaign outcome.

### 30. Retro renderer
Later optional independent Atari ST-inspired pixel renderer, sharing identical simulation, timing, collision and economic rules. Switch without affecting campaign state or battle results.

### 31. Historical museum
Interactive 3D inspection of uniforms, equipment, artillery, cavalry, trains, ships, forts, personalities and campaigns. Verified historical descriptions and sources; distinguish history from simplified rules. Accurately explain slavery and emancipation.

### 32. Timeline and statistics
Historical dates and events vs simulated campaign events; territory changes, battles, victories, defeats, infantry/cavalry/artillery losses, forts, train interceptions, gold, reinforcements and strength over time. Campaign logs, charts and export.

### 33. Campaign editor
Touch-compatible editor for boundaries, ownership, adjacency, rail networks, factions, army positions/composition, forts, resources, events, dates, reinforcements, difficulty and victory conditions. Undo/redo, validation, testing, saving, import/export; versioned declarative campaign packages.

### 34. Battlefield editor
Terrain, mountains, rivers, bridges, trees, buildings, forts, rail tracks, units, obstacles and starting positions. Translate, rotate, scale, delete; test battles directly; validate accessibility and gameplay constraints before save.

### 35. Complete 3D asset library — essential
Accessible from main menu; automatically register every distinct model, including procedural and temporary objects. Categories: characters, infantry, cavalry, artillery, horses, trains/carriages, ships, buildings, forts, vegetation, terrain, equipment, props, animation, materials and textures. Link instances to stable asset IDs.
Per asset: ID, name, category, path/format, interactive 3D preview, 360-degree rotation, zoom/pan, dimensions and scale, triangle count, texture resolution, materials, rig status, animations, collision, attachment points, LODs, gameplay usage, licensing and production status. Preview textured, wireframe, untextured, skeleton, collision, individual animations and alternate lighting.
Import and replace GLB/glTF through Android file picker. Validate format, dimensions, orientation, materials/textures, animation/skeleton, geometry budget and attachment points. Replace visuals independently of gameplay. Keep collision and gameplay logic separate from render geometry; support fallback and rollback.

### 36. Asset commissioning
Export production specifications per asset as readable documents and JSON, plus complete inventory/commissioning list. Include stable ID, description, period, references, dimensions, axes, triangle budget, textures/materials, rig, animation names, collision, sockets, LODs, export format and intended usage. Statuses: missing, temporary, awaiting production, in production, imported, validation failed, approved, production ready. Never falsely approve placeholders. Support faction material variants and shared animation rigs.

### 37. Multiplayer
Human vs AI, human vs human, AI vs AI, strategic hotseat, local network and suitable gamepad play. Simultaneous local combat needs workable multi-controller or two-device scheme, not cramped shared touchscreen. Deterministic synchronised commands. Online multiplayer later independent module; offline single player always available.

### 38. Modding and expansion
Reusable engine with replaceable geography, territory, faction, unit, economic, event, scenario, model, texture, audio and victory-rule packages. Future American Revolution, Napoleonic, Crimean, Franco-Prussian and American Frontier campaigns. Mod Manager import/export, enable/disable, validate compatibility and content. Declarative data, not arbitrary executable code.

### 39. Audio
Spatial infantry/cannon sounds, hooves, footsteps, wooden structures, trains/carriages, ships, wind/rain/thunder, campfires, birds, drums and bugles. Original orchestral music inspired by period styles, dynamic transitions for map, combat, victory and defeat. Independent volume sliders.

### 40. Android optimisation
Initial targets Android 10+, minimum device target 4 GB RAM, recommended 6 GB, stable 30 FPS and optional 60 FPS, adaptive resolution, quality presets, controlled memory/thermal load, offline. Initial geometry budgets 3,000–10,000 triangles for ordinary soldiers and up to 20,000 for close-up characters; 1024 textures standard, 2048 important; tune using actual device measurements. LODs, instancing, atlases, compressed textures, shared rigs, pooling, baked lighting, selective shadows, frustum culling, efficient particles, async loading and resource disposal. Responsiveness before unnecessary detail.

### 41. Settings
Graphics, textures, shadows, vegetation, resolution, FPS, effects, music/sound/ambient volumes, control sensitivity/size/position/transparency, haptics, handedness, UI scaling, camera sensitivity, difficulty, battle speed, autosave and optional retro mode. Persist all settings.

### 42. Save/load
Autosave/manual, multiple slots, resume/delete, export/import, versioned validation and interruption recovery. Preserve territories, units and locations, gold, rail, forts, date, events, mode, expanded systems, progression, pending encounters and random state. Handle corrupt or incompatible saves without crashing. Save atomically.

### 43. Architecture
Independent modules or packages for Android app, UI, renderer, assets, campaign, territories, turns, armies, battle, infantry/cavalry/artillery controllers, physics/collision, rail economy, fort/train/naval/siege engines, strategic/tactical AI, weather, audio, animation, replay, editors, mods, saves and tests. Data-driven rules and clean dependencies, no duplicate systems. Pure simulation testable without renderer.

### 44. Original game verification
Maintain GAMEPLAY_REFERENCE.md: original territory map/adjacency/rail network, scenarios/starting armies, army sizes, movement, merge/overflow, retreat, infantry/cavalry/artillery controls/ammo, fort/train controls, gold, reinforcement, random events, auto resolution and victory. Use original Atari ST manual and recordings. Mark verified facts, unverified assumptions, configurable approximations and new additions separately.

### 45. Milestones
1. Android foundation, working native renderer, touchscreen, menu, build.
2. Strategic map, territory definitions/ownership, legal movement, turns, camera, campaign setup.
3. Tactical infantry/cavalry/artillery, touch, collisions, casualties, retreat, battle results.
4. Rails, gold, reinforcement.
5. Playable fort assault and strategic integration.
6. Playable train interception and economic integration.
7. AI, all original scenarios/events, save/load, complete Classic campaign through victory/defeat.
8. Photorealistic assets, environments, animation, materials, lighting, audio and transitions.
9. Asset inspection, replacement, validation and commissioning exports.
10. Expanded supply/morale/fatigue/naval/siege/development/economy.
11. Editors, mods, museum, timeline, statistics.
12. Replays, retro renderer, spectator, local multiplayer, optional online.
13. Optimisation, regression tests and APK/AAB packaging.
Every milestone leaves a compilable game. Complete Classic before optional expansions; design asset registry from the start.

### 46. Continuous development
Inspect current project, dependencies, architecture, implemented features and build status before editing. Preserve working features, avoid rewrites and duplicates, resolve conflicts, document decisions, update manifest. After substantial changes compile, test, fix errors, check regressions, controls, state and transitions. Where available run ./gradlew assembleDebug, ./gradlew test and ./gradlew lintDebug; instrumentation on emulator/device. Report only genuinely executed successful builds/tests. If tooling unavailable, document limitation and external validation commands.

### 47. QA
Test each historical scenario and both factions; legal/illegal moves, capture/merge, win/lose/retreat, ammo exhaustion, bridges, fort success/failure, train success/failure, gold and reinforcement, events, save/restore, complete campaign, asset import, custom scenarios and renderer switching. Android suspend/restore, multitouch, cutouts, screen sizes, memory, invalid imports, corrupt saves and interrupted loading. Automated deterministic rule tests, integration tests and Android smoke tests.

### 48. Status and documentation
Maintain DEVELOPMENT_STATUS.md, README.md, ARCHITECTURE.md, GAMEPLAY_REFERENCE.md, ASSET_MANIFEST.json, ASSET_PRODUCTION_LIST.json, BUILD_INSTRUCTIONS.md, TEST_REPORT.md and CHANGELOG.md. Document complete/partial/missing work, temporary assets, known bugs, measured build/test/performance results, render limits and next tasks.

### 49. Deliverables
Android Studio-compatible Kotlin source project, Gradle/wrapper and manifest, native renderer, gameplay modules, scenario/configuration data, asset manifest/specifications, persistent saves, tests, documentation, debug APK where supported, release and AAB configuration. Project must build independently of AI Studio.

### 50. Non-negotiable
No website, WebView, static screenshot gameplay, fake buttons/results/builds/tests or disconnected missions. No restoring dead units, no expanded rules in Classic, no misleading finished-asset claims, no discarding working code. Keep one coherent persistent campaign and prioritise native compatibility, correctness, performance and stability.

### 51. Execute
Inspect project and all supplied images, establish native Android architecture, prove 3D rendering, then implement milestones in order. If a session cannot complete everything, finish the highest-priority coherent milestone, preserve working functionality and record precise next tasks. Begin implementation immediately.

## Continuation prompt
Inspect the entire existing Android project, this specification, DEVELOPMENT_STATUS.md, asset manifest and source files. Identify the highest-priority incomplete milestone. Implement it in dependency order; preserve working features and graphical design; do not restart or unnecessarily rewrite. Compile, run available tests, fix errors and regressions, verify integration between map, combat, railway, fort and train missions. Register new assets and update production specifications. Update DEVELOPMENT_STATUS.md with verified results and precise next tasks. Produce updated APK if the environment supports compilation. Perform the work rather than merely describing it.
