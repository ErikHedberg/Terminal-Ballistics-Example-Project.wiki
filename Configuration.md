# Console Variables
**CVarBallisticsDebugDraw** : `bool`  
**Name**: tb.Ballistics.DrawImpactDebug  
**Description**: When set to true, debug lines will be drawn to visualize the path of projectiles. Additionally, debug points will be rendered for impact and penetration. 

**CVarPrintBallisticsDebugInfo** : `bool`  
**Name**: tb.Ballistics.PrintBallisticsDebugInfo  
**Description**: Whether or not to print ballistics debug info. Mostly relates to penetration.  

# An Overview of Configuration Settings

## Physical Materials

**DefaultPhysicalMaterial** : `FName`  
**Default Value:** `"PhysMat.Concrete"`  
**Description**: The fallback material tag to be used when the physical material cannot be determined from a hit result.  
Though stored as an FName, this really points to a gameplay tag.

**PhysicalMaterialMappings** : [`FTBPhysicalSurfaceMappings`](../API#ftbphysicalsurfacemappings)  
**Description**: Contains the mappings between material names, surface types, gameplay tags, and physical materials. This does not apply to custom data tables.

**MaterialPropertiesTable** : `TSoftObjectPtr<UDataTable>`  
**Default Value:** `/TerminalBallistics/Data/MaterialPropertyTable.MaterialPropertyTable`  
**Description**: Data table containing various materials and their properties.  
This is used as a fallback when a material cannot be determined from the built-in table.  
If bOverridePhysMats is set to true, then this table will be used as the primary means of material lookup. (This is slower)

**bOverridePhysMats** : `bool`  
**Default Value:** `false`  
**Description**: Whether or not to use the MaterialPropertiesTable as the primary source for material information.

## Ballistics

**ProjectileTraceChannel** : `TEnumAsByte<ECollisionChannel>`  
**Default Value:** `ECC_GameTraceChannel1`  
**Description**: The Collision Channel to use when tracing for projectile collision.  

**PenetrationComplexity** : [`ETBPenetrationComplexity`](../API#etbpenetrationcomplexity)  
**Default Value:** `Complex`  
**Description**: The type of penetration complexity to use.  
*Only `Complex` mode implemented*

**DefaultDragComplexity** : [`ETBDragComplexity`](../API#etbdragcomplexity)  
**Default Value:** `Basic`  
**Description**: The drag complexity mode to use by default.

**DefaultSimType** : [`ETBProjectileSimulationType`](../API#etbprojectilesimulationtype)  
**Default Value:** `Realtime`  
**Description**: Default simulation type.

**bEnableRicochets** : `bool`  
**Default Value:** `true`  
**Description**: Whether or not ricochets are enabled.

**bEnableProjectileRicochets** : `bool`  
**Default Value:** `true`  
**Description**: Controls whether or not projectiles (not bullets) can ricochet.  
*Note: This property is hidden when `bEnableRicochets` is false.*

**bEnableBulletRicochets** : `bool`  
**Default Value:** `true`  
**Description**: Controls whether or not bullets can ricochet.  
*Note: This property is hidden when `bEnableRicochets` is false.*

**bEnableBulletDeformation** : `bool`  
**Default Value:** `false`  
**Description**: Enables bullet deformation.  Caution: This is a work in progress!

**MaximumProjectileSimulationDuration** : `float`  
**Default Value:** `30.f`  
**Description**: Maximum duration in seconds that a projectile can be simulated.

**MaxProjectilePenetrations** : `int32`  
**Default Value:** `25`  
**Description**: Maximum number of objects that a projectile can penetrate before it is destroyed.

**MinimumPenetrationDepth** : `float`  
**Default Value:** `1e-3`  
**Description**: Minimum penetration depth allowed before simulation of penetration is skipped. 0 Means no limit.

**MaximumProjectileLaunchesPerTick** : `int32`  
**Default Value:** `500`  
**Description**: Maximum number of projectiles that can be launched in a single tick.

**ThreadResponseConsumtionRate** : `int32`  
**Default Value:** `100`  
**Description**: Maximum number of results that will be received from the projectile thread each tick. Increasing this can heavily impact performance.

**ThreadTickFrequency** : `float`  
**Default Value:** `120`  
**Description**: Frequency at which the projectile thread ticks. (ex: A frequency of 60 would result in the projectile thread ticking 60 times per second)

**MaximumProjectileThreads** : `int32`  
**Default Value:** `10`  
**Description**: Maximum number of background threads that can be created and used for projectile simulation.
*The typical number of threads will usually be lower than this. This is only a maximum.*

## Logging

**ExitCodeLogVerbosity** : [`EExitCodeLogLevel`](../API#eexitcodeloglevel)  
**Default Value:** `None`  
**Description**: Enables logging of projectile exit codes to the console and dictates verbosity. Projectile exit codes are generated when a projectile has finished simulation and they indicate the reason for termination.

**ExitCodeLogFilter** : [`EExitCodeLogFilter`](../API#eexitcodelogfilter)  
**Default Value:** `BulletTasks`  
**Description**: Controls whether bullets, projectiles, or both will log exit codes.  
*Note: This property is hidden when `ExitCodeLogVerbosity` is set to `None`.*

## Environment

**EnvironmentData** : [`FEnvironmentData`](../API#fenvironmentdata)  
**Description**: Default world environment information.