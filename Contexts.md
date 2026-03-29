Some effects can only happen if certain conditions are met.

The names below are ones given to certain criteria that apply to multiple effects. Individual effects can have their own criteria.

See the [Effects](https://github.com/Pinsplash/halflife2chaos/wiki/Effects) page to see which contexts apply to which effects, and the custom criteria used by individual effects.

**Boat**: There must be an airboat in the map.

**Buggy**: There must be a buggy or jalopy in the map.

If an effect uses both **Boat** and **Buggy**, the effect will only require one of the two. Effects requiring vehicles will not allow vehicles that have fallen out of the map.

**Enemy Spam**: Combination of **Has Weapon**, **Far Enemy**, and **No Spam NPCs**.

**Extreme**: If chaos_restart or chaos_reset have been used, or **Restart Level** activated, effects with this context are not allowed until a new map has been reached.

**Far Enemy**: In addition to the effects of **Has Weapon**, certain maps where you are separated from an important NPC, whose death will cause a game reset, are not allowed.

**Has Weapon**: The player must have a weapon. The map must also not be one of the first few maps of Episode One or Two, where the player only has the normal gravity gun.

**Pickups**: There must be pickups in the map and the player must be above 50 health.

**Player Teleport**: In addition to the effects of **Extreme**, the player must not be in a map where a softlock could be caused by teleporting the player.

**Quickclip Off**: The player must not be in the quickclip state or in a vehicle.

**Need Gravity Gun**: In addition to the effects of **Has Weapon**, the map must not be one that would cause a softlock if the gravity gun was lost.

**No Invuln**: The player must not be invulnerable. This mainly affects the first few maps of Point Insertion.

**No Spam NPCs**: The map must not have any NPCs spawned by an effect that spawns many of an NPC.

**No Vehicle**: There must not be a vehicle in the map.

**Water**: There must be water in the map.