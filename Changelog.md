# Changelog

<ins>Latest Version: v1.0.69</ins>

## v1.0.69
- Fixed GameplayTag not being pulled from data asset correctly
- Removed internal testing debug log that is not required
- Fixed bug where skeletal mesh collisions would sometimes give an incorrect thickness
- Added 'ForceShowPluginContent' metadata specifier to blueprint exposed bullet data asset parameters
- Misc cleanup and IWYU improvements

## v1.0.68
- Crashfix when compiling with certain versions of MSVC (Removed internal testing debug log. Credit to VaaniTheOttsel for finding this)
- Crashfix for synchronous bullet firing function
- Added "PreviousPenetrations" to impact result
- Minor wound cavity radii change

## v1.0.67
- Fixed "Ceramic" physical material asset using incorrect surface type and tags
- Improved skeletal mesh collision algorithm<sup>1</sup>
- Added a synchronous bullet firing function which runs on the game thread
- Improved wound cavity radii calculation<sup>2</sup>
- Improved bullet deformation

<sup>1</sup>Previously, collision tests were performed against the physics body of each bone, but those bodies could be made of multiple collision shapes which could lead to erroneous results. Instead, collisions are tested against individual collision shapes within each physics body, allowing for more precise and accurate collision detection.  
  
<sup>2</sup>Permanent cavity radius is now based on the radial stress exerted by the bullet, while the temporary cavity radius is determined using Von Mises failure criteria with a stress tensor calculated using the analytic solution to a rigid parabolic indenter in an elastic half-space.

## v1.0.66
- Performance improvements<sup>1</sup>
- Fixed crash in packaged builds where preset bullets were not being initialized
- Improvements to the "Simplified" penetration calculation mode
- Penetration tweaks
- Fixed incorrect calculation of frontal cross-sectional area in some cases
- Removed "Instant" simulation option as it was not working as intended. A replacement is planned for an upcoming release
- Made game mode functions virtual
  
  
<sup>1</sup>: Details:
- Drag calculation: ($\sim 2.9\mu s\ \text{down to} \ \sim 300ns$) ~89% speed increase
- Penetration calculation: ($\sim 9.17\mu s\ \text{down to} \ \sim 3.7\mu s$) ~59% speed increase

## v1.0.65
- Added warnings to the custom "FireBullet" node
- Fix to injury detection not capturing the material when surface types don't match or are not set up
- Added TaskGuard to debug drawing task to mitigate the chances of related crashes
- Fixed generation of spread vectors in `FTBSpreadParams`
- Added ability to specify a custom function to be called to calculate penetration (currently only available in C++), will be extended in future
- Added option for simplified penetration calculations, customizable per material. These can be enabled globally in the configuration or by material. See [`FTBSimplyPhysMatProperties`](API#ftbsimplephysmatproperties) for more detail.

## v1.0.64
- Fixed missing module directory warning
- File organization and separation of types
- Game mode events are now marked `BlueprintNativeEvent` instead of `BlueprintImplementableEvent`, allowing for C++ overrides
- Include directive optimization and cleanup
- Misc cleanup and IWYU enforcement

## v1.0.62
- Fixed multiple crashes related to the simulation of a large number of projectiles
- Added "TracerActivationDistance" parameter to allow for control of when tracers are activated
- Added "GravityMultiplier" parameter to allow for control of the influence of gravity on projectiles (Credit to Aquilus107 for this suggestion)
- Increased size of default tracer systems for better visibility (Credit to Xerronn for this suggestion)
- Added custom "Fire Bullet" node which allows for easy use of callbacks without binding events
- Added `ITBDynamicMaterialPropertyManager` interface, which allows for objects to override their material properties (Credit to Ttocs for this suggestion)
- Updated some of the default material properties
- Updated some bullet properties
- Rework and refinement of penetration calculations, influenced by ["Exact Solutions of Axisymmetric Contact Problems"](https://library.oapen.org/handle/20.500.12657/23291) by Valentin L. Popov, Markus Heß, and Emanuel Willert.
- Cleanup of `UTerminalBallisticsSubsystem`, removing a lot of unnecessary function overrides
- Increased overall time efficiency of projectile threads

## v1.0.58
- Fixed "Print Debug Info" and "Draw Debug Traces" options not working
- Fixed crashes that could occur when rapidly adding projectiles/bullets
- Changed bulk projectile/bullet addition method
- Added .380ACP, .45ACP, and 5.7x28mm bullets
- Minor changes to ballistic properties of some bullets
- Further reduced launch delay
- Improved external ballistics simulation with corrective substepping
- Significantly improved performance of large concurrent simulations
- Improved thread safety
- Started framework for multi-projectile "bullets" such as buckshot
- Refined G1 drag curve, added drag model for spherical projectiles
- Improved fluid interaction
- Added full support for UE 5.4
- Implemented strict IWYU enforcement, latest include order, latest build settings, and C++ 20 support for versions installed to UE 5.2+

## v1.0.56
- Fixed FTBImpactParams serialization
- Added "IgnoreOwnerDistance" to prevent projectiles from colliding with their owner prematurely
- Reduced time between projectile launch and first update
- General serialization improvements to reduce networked struct size
- Cleaned up unused #include statements
- Stricter IWYU adherence
- Added serialization unit tests to cover a majority of the serialized structs

## v1.0.55
- Added "Fly-By" interface to allow actors to be notified when a projectile passes near them
- Fixed `OnInjure` delegate not being correctly fired in some cases
- Added .338 and 9x18mm
- Added `TBIgnore` and `TBIgnorePenetration` tags
- Improved GC resilience
- Fixed dedicated server crash
- Fixed error that could occur when constructing or accessing the `FTBPresetMaterialProperties` struct

## v1.0.53
- Fixed crash on AMD hardware when using the `GenerateLaunchParamsDistributedOnSphere` function.
- Added "Radius" input to `GenerateLaunchParamsDistributedOnSphere`
- Fixed bug where the exit hit result was incorrectly returned in place of the initial impact hit result.
- Fixed bug where projectiles and bullets would be prematurely removed if one was
- Updated ricochet calculation to account for the ricochet settings of the projectile.
- Further improved surface detection of pawns/players/hit-zones
- Removed "ApparentSurfaceArea" property from bullets as part of the ongoing effort to simplify bullet creation.
- Removed deprecated ricochet functions.

## v1.0.52
- Added helper function for bulk projectile addition `GenerateLaunchParamsDistributedOnSphere` so that it doesn't have to be done in blueprint. (~1-5ms performance gain vs blueprint).
- Added "MuzzleVelocity" property to bullets to allow you to store a standard muzzle velocity for each bullet.
- Fixed incorrect penetration calculation.
- Misc performance optimizations.

## v1.0.51
- Reduced memory footprint of projectiles and threads
- Improved performance
- Fixed contention over query for physical material from a material instance
- Added more profiling events
- Increased likelihood of new threads being created to handle task overflow
- Improved task and thread cleanup both during play and at end of play
- Fixed projectile injury events not firing
- Fixed stack overflow caused by traces against dense geometry. (increased thread stack size)
- Stopped injuries from overriding valid physical material on actors/components in the hit result
- Added plain tag to flag actors/components for injury
- Tracers no longer reference invalid material

## v1.0.50
- Added tracers
- Added two variations of .300 AAC Blackout (110gr Hornady A-MAX and 220gr Federal Subsonic)
- Overhauled projectile penetration calculations
- Added versions of `AddAndFireProjectiles` which can take delegates
- Misc crashfixes
- Fixed exit hits not having the proper location
- Fixed potential issue when serializing bullets
- Fixed incorrect physical materials being returned in certain cases
- Added static helper struct to access the subsystem without calling `World->GetSubsystem()`  
  `FTBGetSubsystemHelper::GetTBSubsystem()`

## v1.0.44
- Added two new variations of 5.56x45. M855A1 EPR and M856 (Tracer)*
- Changed default 5.56x45 bullet to be the modern and more widely used M855A1. It was previously M855 Ball.
- Updated bullet ricochet criteria to be slightly more lenient.
- Added safeguards to prevent cases where nullptrs were included in delegate broadcasts due to the structs being GCed while waiting for the task graph to execute them. Though this does not prevent bad data from being sent for some impacts and injury events, it does prevent them from causing a crash due to blueprint not checking for nullptrs. Note: During a test where 500 bullets were fired per frame at a target for 1 hour, ~0.5% of the resulting injury events contained bad data. In these cases, a property called "bIsValid" will be set to false.
- Added an option to ignore impact/injury events where the data would be invalid. This is true by default.
- Renamed some data types to prevent name collisions.
- Moved physical material class into the `PhysMatManager/PhysMatManager.h` file.
- Added "StrainRateFactor" material property.

**New data type names**
- `UPhysicalMaterialWithTags` has been renamed to `UTBPhysicalMaterialWithTags`
- `FProjectile` has been renamed to `FTBProjectile`
- `FProjectileInjuryParams` has been renamed to `FTBProjectileInjuryParams`
- `FProjectilePhysicalProperties` has been renamed to `FTBProjectilePhysicalProperties`
- `FBulletPhysicalProperties` has been renamed to `FTBBulletPhysicalProperties`

*Tracer not functional yet.

## v1.0.43
- A few more penetration tweaks
- Started work on fluid penetration
- Added external linkage to functions in the "DistributePointsOnSphere" namespace and some others. This should fix the blueprint function libraries being unable to access those functions when the plugin is imported.

## v1.0.42
- Penetration adjustments
- Removal of unused delegates from the engine subsystem
- Extra safeguards to prevent end of PIE session crashes
- Added the [gcem](https://github.com/kthohr/gcem) library for some improved compile-time calculations.
- Started cleanup of dependencies, ensured compliance with IWYU methodology.
- Switched wind data collection method to use the native functions used by SpeedTree and others.
- Added "WindSpeedMultiplier" property to configuration. This allows for custom scaling of wind.
- Improved surface property detection algorithm.
- Improved thread cleanup

## v1.0.41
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