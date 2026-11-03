* **Zero Gravity**: Removes gravity. (sv_gravity 0)
* **Super Gravity**: Makes gravity stronger. (sv_gravity 1800)
* **Low Gravity**: Makes gravity weaker. (sv_gravity 200)
* **Invert Gravity**: Makes gravity push upward. (sv_gravity to the inverse of what it currently is)
* **Pause Physics**: Makes physically simulated things stop moving. (phys_timescale 0)
  * Contexts: **No Vehicle**, cannot occur on some maps to avoid softlocks.
* **Fast Physics**: Makes physically simulated things move faster. (phys_timescale 4)
* **Slow Physics**: Makes physically simulated things move slower. (phys_timescale 0.25)
* **Black Hole**: Pulls objects towards the player. Strength scales with global gravity setting.
* **Repulsive**: Pushes things away from the player. Strength scales with global gravity setting.
* **Stop**: Makes the player stop moving. The player's vehicle will stop working. They can still fall and get pushed by other things.
* **Super Speed**: Makes the player move very quickly. (4000 units/second)
* **Lock Vehicles**: Locks vehicles, then unlocks them when the effect ends.
  * Contexts: **Boat**, **Buggy**
* **World of Hate**: Makes all NPCs attack each other and the player. Important ally NPCs will not attack the player or other important ally NPCs.
  * Contexts: Cannot occur on some maps to avoid softlocks.
* **World of Love**: Makes all NPCs stop attacking other NPCs and the player. The player cannot hurt NPCs.
* **World of Apathy**: Makes all NPCs stop doing anything related to combat.
* **World of Fear**: Makes all NPCs afraid of other NPCs and the player. Important ally NPCs will not attack the player or other important ally NPCs.
  * Contexts: Cannot occur on some maps to avoid softlocks.
* **Teleport to Random Place**: Teleports the player to a random place in the map.
  * Contexts: **Player Teleport**
* **Spawn Random Vehicle**: Spawns a random (non-wrecked) vehicle. Vehicle size scales with player size.
* **Spawn Random NPC**: Spawns a random NPC.
* **Water World**: The game pretends the player is underwater. The player will not count as underwater when in a vehicle.
  * Contexts: **Pickups**
* **Where Are The Objects?**: Hides most things. (r_drawfuncdetail 0, r_drawstaticprops 0, r_drawentities 0)
* **Ultra Low Detail**: Makes the game's graphics have very low detail. (mat_picmip 4, r_lod 6, mat_filtertextures 0, mat_filterlightmaps 0)
* **Player is Huge**: Makes the player double their size.
* **Player is Tiny**: Makes the player half their size.
* **No Looking Left/Right**: Player cannot look left or right.
* **No Looking Up/Down**: Player cannot look up or down.
* **Didn't Skip Arm Day**: Player can grab things from far away, pick up much heavier things, and throw things much farther. Only with hands.
* **Give Random Weapon**: Gives a random weapon.
* **Give All Weapons**: Gives all weapons.
* **Drop Weapons**: Drops the player's weapons.
  * Contexts: **Need Gravity Gun**
* **Grenade Guns**: All bullets are replaced with grenades. Grenades shot by friendly NPCs are colored blue.
  * Contexts: **No Invuln**
* **Wobbly**: Moves the player's camera back and forth vigorously. Strength scales with player size.
* **Funny Number**: Sets the player's health to 4 and armor to 20.
  * Contexts: **No Invuln**
* **Left 4 Dead**: Spawns 15 zombies near the player and more in hidden places.
  * Contexts: **Enemy Spam**
* **NPCs Explode on Death**: You know.
* **Teleporter Bullets**: All bullets cause the shooter to teleport to the place the bullet landed. Some objects are excluded from this effect because they would break or cause significant lag.
  * Contexts: Cannot occur on some maps to avoid softlocks.
* **Credits**: Plays the game's credits.
* **Superhot**: Mimics the game _Superhot_. The speed of the game increases with the player's movement speed.
* **Supercold**: Opposite of **Superhot**. The speed of the game _decreases_ with the player's movement speed.
* **Double Barrel Shotgun**: Shotguns launch two barrels instead of bullets, or three if using the secondary fire.
  * Contexts: There must be a shotgun in the map.
* **Enable Quickclip**: Turns on the quickclip state, which is used by speedrunners to travel through things. You might not like this if you're not familiar with it.
  * Contexts: **Quickclip Off**, cannot occur on some maps to avoid softlocks.
* **Disable Quickclip**: Turns off the quickclip state.
  * Contexts: Quickclip must be on.
* **Solid Triggers**: Makes all of the game's triggers solid.
* **Pretty Colors**: Colors all colorable objects.
* **Beer I owed ya**: Spawns a beer bottle as large as the room will allow, unless going any larger would cause significant lag.
* **Annoying Alyx**: Spawns an evil Alyx with her gun. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Noriko, No!**: Spawns an evil Noriko in a crane. See note about evil NPCs below.
  * Contexts: Cannot occur on some maps because the crane would most likely not be able to do anything because of the map's design. It also cannot occur on any map with a citadel vaporizing beam thing, because the game will crash if the crane's magnet is removed.
* **Why So Rushed?**: Makes the level loading triggers stop working. They will continue working when the effect ends.
  * Contexts: Cannot occur on some maps to avoid crashes.
* **Floor Is Lava**: Standing on the ground burns the player. You can stand on any non-floor surface to avoid being hurt.
  * Contexts: **No Invuln**, **Quickclip Off**
* **Play Random Song**: Plays a song.
* **Grabby**: Makes the player attempt to grab things constantly.
  * Contexts: **No Vehicle**
* **Orthographic Camera**: Turns on the orthographic camera view.
* **Surprise Reforestation!**: Spawns trees around the player. There can be up to 80 trees, but some will not be spawned to avoid making the area impossible to navigate.
* **Spawn Mounted Gun**: Spawns a random kind of mounted gun.
* **Restart Level**: Restarts the level.
  * Contexts: **Extreme**
* **Remove All Pickups**: Removes all pickups in the map.
  * Contexts: **Pickups**, **Need Gravity Gun**, cannot occur on some maps to avoid softlocks or making the level too hard.
* **Suppression Field Hiccup**: Clones all NPCs. If an important NPC dies and a clone of them exists in the map, the clone will replace them.
  * Contexts: **No Spam NPCs**, cannot occur on some maps to avoid softlocks.
* **Vision Machine Broke**: Makes the game only render what was being rendered at the time the effect started. (r_lockpvs 1, r_drawskybox 0) The skybox is disabled to avoid flashing problems.
* **Deja Vu?**: Loads the most recent save, then teleports the player to where they were at the moment of loading. (reload setpos)
  * Contexts: **Player Teleport**
* **Bumpy Road**: Makes invisible bumps in front of the vehicle.
  * Contexts: **Buggy**
* **Broken Brakes**: Makes the vehicle have to come to a complete stop before it can change forward/backward direction.
  * Contexts: **Buggy**
* **Force In/Out Vehicle**: Puts the player into a vehicle if they're not in one. Makes the player leave their vehicle if they're in one.
  * Contexts: **Buggy**, **Boat**, **Player Teleport**. This effect ignores **Player Teleport** if the player is currently in a vehicle, because forcing a player to exit a vehicle does not move them very far away.
* **Remove Random Weapon**: Removes a random weapon from the player.
  * Contexts: **Need Gravity Gun**, cannot occur unless the player has multiple weapons, cannot occur on d2_coast_11 to avoid a softlock.
* **Laggy NPCs**: NPC animations lag behind what they're really doing. (cl_interp_npcs 5)
* **Ran Out Of Glue**: Turns on physical simulation for all objects capable of using it and breaks attachments that keep things like pulleys working. Excludes most invisible things to avoid cases where objects can appear to not work because the functional part of an object separated from the visible part.
  * Contexts: **Extreme**, cannot occur on some maps to avoid softlocks.
* **No Climbing**: Prevents the player from going up most inclines and using ladders. Stairs must be jumped up.
  * Contexts: Cannot occur on d1_trainstation_05 because it's a bad map to be introduced to the effect on.
* **No Saving**: The game can't be saved.
* **No One Can Reload**: No one can reload.
  * Contexts: **Has Weapon**
* **You Teleport?**: NPCs teleport to their destinations.
  * Contexts: Cannot occur on some maps to avoid softlocks. ep2_outland_12 is because the striders would instantly teleport to the silo, guaranteeing you'd be stuck in a fail state the entire time the effect was on.
* **Death Water**: Water kills the player when touched.
  * Contexts: **Water**
* **Color Incorrection**: Generates a color correction lookup table and applies it. Color correction must be enabled in the video settings menu to see the effect.
* **Bastard Barney**: Spawns an evil Barney with an AR2. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Good Man**: Spawns a friendly Gman with an RPG. It is okay if he dies.
* **Krazy Kleiner**: Spawns an evil Kleiner with a shotgun. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Griefing Grigori**: Spawns an evil Grigori with his gun. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Malignant Mossman**: Spawns an evil Mossman with a crowbar. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Vexing Vortigaunt**: Spawns an evil Vortigaunt. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Spam Alt Fire**: Make the player use their right click function constantly.
* **Vampires**: The player and NPCs gain health upon damaging enemies, equal to the damage dealt.
* **Swap Health & Suit Power**: Swaps the values of the player's health and suit power. If the player has no suit power, they die.
* **Yaw Is Roll**: The player's camera's roll value is made to always match its yaw value.
* **Normal Vision**: Sets variables to show normal maps. (mat_normalmaps 1, mat_normals 1, r_3dsky 0, r_drawskybox 0) The skybox is disabled to avoid flashing problems.
* **Give Everyone RPGs**: Gives all NPCs RPGs.
* **Touch the Grass**: Heals the player when they're standing on grass.
  * Contexts: Cannot occur on maps with little to no grass.
* **Changing Pitch**: NPCs say voicelines at varying pitches.
* **Logic Explosion**: All entities are sent a random input. Reactions vary widely.
  * Contexts: **Extreme**
* **Seeing Vision**: Models use the screen texture. (_rt_FullFrameFB)
  * Contexts: Cannot occur on d3_c17_01 to avoid a crash.
* **Camera Gravity**: Gravity direction matches camera direction.
* **Classic Physics**: Makes things unable to rotate, emulating HL1 physics.
* **DVD Crosshair**: Makes the crosshair bounce around on the screen. Things related to the crosshair (e.g. direction gun fires) will follow the crosshair's motion.
* **Hands-on Dr. Breen**: Spawns an evil Breen with a gravity gun. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **On The Run**: Spawns metrocops in hidden places.
  * Contexts: **Enemy Spam**
* **Sector Sweep**: Spawns 20 scanners near the player.
  * Contexts: **No Spam NPCs**
* **AR3s**: AR2 energy balls home onto enemies and are generally stronger.
  * Contexts: The player must have energy ball ammo, or an energy ball ammo pickup must exist somewhere in the map, or a Combine elite soldier must exist somewhere in the map.
* **What a Spider Does**: All walls and ceilings are climbable using HL1 ladder movement.
* **Timeskip**: Quickly turns up host_timescale, then sets it back to normal. The result is that the game skips many seconds into the future.
* **Full Auto**: Anytime a weapon is fired, its entire clip is forcibly used at once.
  * Contexts: **Has Weapon**
* **Mirror World**: In all regards except HUD, flips the screen. Audio and input are included.
* **Evil Eli**: Spawns an evil Eli with a crossbow. See note about evil NPCs below.
  * Contexts: **Far Enemy**
* **Don't Shoot The Gulls**: Spawns a bunch of seagulls which will cause a game over if killed.
* **Funny Feeling**: Stretches and contracts screen (r_aspectratio)

Evil NPCs: Evil NPCs will attack anything that lives. Evil NPCs spawn in hidden locations to make them harder to kill, except **Noriko, No!**. It is always okay to kill evil NPCs. All evil NPC effects use the **Far Enemy** context except **Noriko, No!**.

Effect-spawned NPCs: If an important NPC dies and a clone of them exists in the map, the clone will replace them.