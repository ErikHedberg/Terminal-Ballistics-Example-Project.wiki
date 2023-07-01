# Console Variables
**CVarBallisticsDebugDraw** : `bool`  
**Name**: tb.Ballistics.DrawImpactDebug  
**Description**: When set to true, debug lines will be drawn to visualize the path of projectiles. Additionally, debug points will be rendered for impact and penetration. 

**CVarBallisticsDebugDrawRealtime** : `bool`  
**Name:** tb.Ballistics.RealtimeDebugDraw  
**Description:** If true, ballistics debug drawing will be done in realtime. (CVarBallisticsDebugDraw must be true for this to take effect)

**CVarPrintBallisticsDebugInfo** : `bool`  
**Name**: tb.Ballistics.PrintBallisticsDebugInfo  
**Description**: Whether or not to print ballistics debug info. Mostly relates to penetration.  

# Default Engine Configuration
As part of the config files in this plugin, there are some settings that pertain to the engine which *should* be automatically added (but might not be).
The main settings of concern are the "SurfaceTypes" which are rather tedious to enter by hand so they are included in the configuration.
Along with those, there are collision settings to configure the "Projectile" trace channel and its interaction and collision responses to other objects. These settings can be found in the "BaseEngine.ini" file under the "Config" folder of the plugin. Additionally, they are available at the bottom of the page, [here](#baseengineini).  
If you wish to enter these manually, they should be placed inside the "DefaultEngine.ini" config file in your project.

# Plugin Configuration Settings

## Physical Materials

**DefaultPhysicalMaterial** : `FName`  
**Default Value:** `"PhysMat.Concrete"`  
**Description**: The fallback material tag to be used when the physical material cannot be determined from a hit result.  
Though stored as an FName, this really points to a gameplay tag.

**PhysicalMaterialMappings** : [`FTBPhysicalSurfaceMappings`](API#ftbphysicalsurfacemappings)  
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

**SimulationNetMode** : [`ETBSimTaskNetMode`](API#etbsimtasknetmode)  
**Default Value:** `Server`  
**Description:** Controls whether simulations can be run by the client, server, or both.  

**ProjectileTraceChannel** : `TEnumAsByte<ECollisionChannel>`  
**Default Value:** `ECC_GameTraceChannel1`  
**Description**: The Collision Channel to use when tracing for projectile collision.  

**PenetrationComplexity** : [`ETBPenetrationComplexity`](API#etbpenetrationcomplexity)  
**Default Value:** `Complex`  
**Description**: The type of penetration complexity to use.  
*Only `Complex` mode implemented*

**DefaultDragComplexity** : [`ETBDragComplexity`](API#etbdragcomplexity)  
**Default Value:** `Basic`  
**Description**: The drag complexity mode to use by default.

**DefaultSimType** : [`ETBProjectileSimulationType`](API#etbprojectilesimulationtype)  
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

**ExitCodeLogVerbosity** : [`EExitCodeLogLevel`](API#eexitcodeloglevel)  
**Default Value:** `None`  
**Description**: Enables logging of projectile exit codes to the console and dictates verbosity. Projectile exit codes are generated when a projectile has finished simulation and they indicate the reason for termination.

**ExitCodeLogFilter** : [`EExitCodeLogFilter`](API#eexitcodelogfilter)  
**Default Value:** `BulletTasks`  
**Description**: Controls whether bullets, projectiles, or both will log exit codes.  
*Note: This property is hidden when `ExitCodeLogVerbosity` is set to `None`.*

## Environment

**EnvironmentData** : [`FEnvironmentData`](API#fenvironmentdata)  
**Description**: Default world environment information.





# Configuration file settings
## BaseEngine.ini

```
[/Script/Engine.CollisionProfile]
```
```
+DefaultChannelResponses=(Channel=ECC_GameTraceChannel10,DefaultResponse=ECR_Block,bTraceType=False,bStaticObject=False,Name="Projectile")
+EditProfiles=(Name="NoCollision",CustomResponses=((Channel="Projectile",Response=ECR_Ignore)))
+EditProfiles=(Name="Trigger",CustomResponses=((Channel="Projectile",Response=ECR_Ignore)))
+EditProfiles=(Name="OverlapAll",CustomResponses=((Channel="Projectile",Response=ECR_Ignore)))
+EditProfiles=(Name="OverlapAllDynamic",CustomResponses=((Channel="Projectile",Response=ECR_Ignore)))
+EditProfiles=(Name="UI",CustomResponses=((Channel="Projectile",Response=ECR_Ignore)))
```  
------
```
[/Script/Engine.PhysicsSettings]
```
```
+PhysicalSurfaces=(Type=SurfaceType1,Name="Acrylic")
+PhysicalSurfaces=(Type=SurfaceType2,Name="Aluminum")
+PhysicalSurfaces=(Type=SurfaceType3,Name="Asphalt")
+PhysicalSurfaces=(Type=SurfaceType4,Name="Bone")
+PhysicalSurfaces=(Type=SurfaceType5,Name="Brass")
+PhysicalSurfaces=(Type=SurfaceType6,Name="Brick")
+PhysicalSurfaces=(Type=SurfaceType7,Name="CarbonFiber")
+PhysicalSurfaces=(Type=SurfaceType8,Name="CastIron")
+PhysicalSurfaces=(Type=SurfaceType9,Name="Ceramic")
+PhysicalSurfaces=(Type=SurfaceType10,Name="Concrete")
+PhysicalSurfaces=(Type=SurfaceType11,Name="Copper")
+PhysicalSurfaces=(Type=SurfaceType12,Name="Drywall")
+PhysicalSurfaces=(Type=SurfaceType13,Name="Flesh")
+PhysicalSurfaces=(Type=SurfaceType14,Name="Glass")
+PhysicalSurfaces=(Type=SurfaceType15,Name="HardenedSteel")
+PhysicalSurfaces=(Type=SurfaceType16,Name="HardPlastic")
+PhysicalSurfaces=(Type=SurfaceType17,Name="Hardwood")
+PhysicalSurfaces=(Type=SurfaceType18,Name="Ice")
+PhysicalSurfaces=(Type=SurfaceType19,Name="Kevlar")
+PhysicalSurfaces=(Type=SurfaceType20,Name="Lead")
+PhysicalSurfaces=(Type=SurfaceType21,Name="Limestone")
+PhysicalSurfaces=(Type=SurfaceType22,Name="Paper")
+PhysicalSurfaces=(Type=SurfaceType23,Name="Plastic")
+PhysicalSurfaces=(Type=SurfaceType24,Name="Polystyrene")
+PhysicalSurfaces=(Type=SurfaceType25,Name="Rubber")
+PhysicalSurfaces=(Type=SurfaceType26,Name="Softwood")
+PhysicalSurfaces=(Type=SurfaceType27,Name="Steel")
+PhysicalSurfaces=(Type=SurfaceType28,Name="Titanium")
+PhysicalSurfaces=(Type=SurfaceType29,Name="TungstenCarbide")
```
## DefaultTerminalBallistics.ini
`[/Script/TerminalBallistics.TBConfiguration]`
```
DefaultPhysicalMaterial="PhysMat.Concrete"
MaterialPropertiesTable=/TerminalBallistics/Data/MaterialPropertyTable.MaterialPropertyTable
EnvironmentData=(WorldAltitude=0.000000,WorldTemperature=10.000000,WorldHumidity=0.500000)
ProjectileTraceChannel=ECC_GameTraceChannel10
DefaultDragComplexity=ATMOSPHERIC
DefaultSimType=Realtime
PhysicalMaterialMappings=(bOverwriteConfig=False,Mappings=(("Acrylic", (Tag=(TagName="PhysMat.Acrylic"),SurfaceType=SurfaceType1,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Acrylic.Acrylic")),("Aluminum", (Tag=(TagName="PhysMat.Aluminum"),SurfaceType=SurfaceType2,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Aluminum.Aluminum")),("Asphalt", (Tag=(TagName="PhysMat.Asphalt"),SurfaceType=SurfaceType3,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Asphalt.Asphalt")),("Bone", (Tag=(TagName="PhysMat.Bone"),SurfaceType=SurfaceType4,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Bone.Bone")),("Brass", (Tag=(TagName="PhysMat.Brass"),SurfaceType=SurfaceType5,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Brass.Brass")),("Brick", (Tag=(TagName="PhysMat.Brick"),SurfaceType=SurfaceType6,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Brick.Brick")),("CarbonFiber", (Tag=(TagName="PhysMat.CarbonFiber"),SurfaceType=SurfaceType7,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/CarbonFiber.CarbonFiber")),("CastIron", (Tag=(TagName="PhysMat.CastIron"),SurfaceType=SurfaceType8,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/CastIron.CastIron")),("Ceramic", (Tag=(TagName="PhysMat.Ceramic"),SurfaceType=SurfaceType9,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Ceramic.Ceramic")),("Concrete", (Tag=(TagName="PhysMat.Concrete"),SurfaceType=SurfaceType10,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Concrete.Concrete")),("Copper", (Tag=(TagName="PhysMat.Copper"),SurfaceType=SurfaceType11,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Copper.Copper")),("Drywall", (Tag=(TagName="PhysMat.Drywall"),SurfaceType=SurfaceType12,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Drywall.Drywall")),("Flesh", (Tag=(TagName="PhysMat.Flesh"),SurfaceType=SurfaceType13,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Flesh.Flesh")),("Glass", (Tag=(TagName="PhysMat.Glass"),SurfaceType=SurfaceType14,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Glass.Glass")),("HardenedSteel", (Tag=(TagName="PhysMat.HardenedSteel"),SurfaceType=SurfaceType15,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/HardenedSteel.HardenedSteel")),("HardPlastic", (Tag=(TagName="PhysMat.HardPlastic"),SurfaceType=SurfaceType16,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/HardPlastic.HardPlastic")),("Hardwood", (Tag=(TagName="PhysMat.Hardwood"),SurfaceType=SurfaceType17,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Hardwood.Hardwood")),("Ice", (Tag=(TagName="PhysMat.Ice"),SurfaceType=SurfaceType18,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Ice.Ice")),("Kevlar", (Tag=(TagName="PhysMat.Kevlar"),SurfaceType=SurfaceType19,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Kevlar.Kevlar")),("Lead", (Tag=(TagName="PhysMat.Lead"),SurfaceType=SurfaceType20,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Lead.Lead")),("Limestone", (Tag=(TagName="PhysMat.Limestone"),SurfaceType=SurfaceType21,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Limestone.Limestone")),("Paper", (Tag=(TagName="PhysMat.Paper"),SurfaceType=SurfaceType22,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Paper.Paper")),("Plastic", (Tag=(TagName="PhysMat.Plastic"),SurfaceType=SurfaceType23,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Plastic.Plastic")),("Polystyrene", (Tag=(TagName="PhysMat.Polystyrene"),SurfaceType=SurfaceType24,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Polystyrene.Polystyrene")),("Rubber", (Tag=(TagName="PhysMat.Rubber"),SurfaceType=SurfaceType25,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Rubber.Rubber")),("Softwood", (Tag=(TagName="PhysMat.Softwood"),SurfaceType=SurfaceType26,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Softwood.Softwood")),("Steel", (Tag=(TagName="PhysMat.Steel"),SurfaceType=SurfaceType27,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Steel.Steel")),("Titanium", (Tag=(TagName="PhysMat.Titanium"),SurfaceType=SurfaceType28,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Titanium.Titanium")),("TungstenCarbide", (Tag=(TagName="PhysMat.TungstenCarbide"),SurfaceType=SurfaceType29,PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/TungstenCarbide.TungstenCarbide"))))
```
