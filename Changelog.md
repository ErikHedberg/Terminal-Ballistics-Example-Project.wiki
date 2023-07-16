# Changelog

## v1.0.41 (Pending approval)
- Various bugfixes
- Various QoL functions added to PhysMatManager
- Added external linkage to some structs that were missing it.

**Bugfixes**
- Changed thread pool cleanup to kill active projectiles before removing them.
- Fixed crash where a physical material asset was checked for validity during a GC sweep or autosave. (What are the odds?)
- Fixed crash when a component's FBodyInstance was accessed while the game was shutting down.
- Fixed crash during game shutdown when the task graph thread dispatches all remaining tasks, where any of my delegate tasks would no longer be valid.

**QoL**
- PhysMatManager
  - Added "Contains" functions for gameplay tags, surface types, and physical material assets.
  - Added getter that accepts a physical material asset. `GetFromPhysicalMaterial(UPhysicalMaterial*, bool&) const`
  - Added function to get the FGameplayTag associated with an FPhysMatPropertiesStruct. (Not strictly necessary, since FPhysMatProperties already contains one)
  - Added getter to retrieve the physical material asset associated with an FPhysMatProperties struct. `GetPhysicalMaterialForPhysMat(const FPhysMatProperties&) const`
  - Added getter for the FGameplayTag-FPhysMatProperties map.

 

## v1.0.4
- Completely reworked material lookup and customization system
- Added deterministic ricochets.
- Added per-material ricochet properties
- Simplified setup
- Adjusted penetration calculations

## v1.0.25
- Fixed packaging errors.
- Reduced chances of simply object penetrations being split into two events.
- Renamed structs to avoid name collisions.
- Added utility for distributing points on a sphere. (Used for the grenade example)
- Improved projectile thread cleanup.

## v1.0.24

- Added client-side simulation options
- Changed projectile Ids to be GUIDs which will help facilitate synchronization of projectiles between the client and server.
- Added FPhysMatRegistry and FTBPhysMatMapping, which allow for easier and more robust setup of mappings between gameplay tags, physical material assets, surface types, and FPhysMatProperties.
- Further improved detection of surface types

## v1.0.22

- Started work on more bullets
- Increased hit accuracy
- Improved physical material recognition
- Added support for Linux and Mac

**Bugfixes**
  - Fixed issue where hits wouldn't be detected properly if using UE 5.2
  - Fixed crash caused by empty query params
  - Fixed crash that occurred when "onInjure" delegates were broadcast

**QOL**
  - Removed unnecessary serialization for various structs so that assets won't break if the struct is altered in future versions
  - Allowed for "Flesh" and "Bone" component/actor tags to be used so that you don't need to implement IGameplayTagAssetInterface everywhere