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

**CVarWorkerThreadStackSize** : `int32`  
**Name**: tb.Thread.WorkerThreadStackSize  
**Description**: Amount of memory available to each worker thread. \(KiB\)  
**Default Value**: 256  
*Note: This should be used with caution, as low values can cause stack overflow errors and high values can result in increased memory usage.*  

# Default Engine Configuration
As part of the config files in this plugin, there are some settings that pertain to the engine which *should* be automatically added (but might not be).
The main settings of concern are the "SurfaceTypes" which are rather tedious to enter by hand so they are included in the configuration.
Along with those, there are collision settings to configure the "Projectile" trace channel and its interaction and collision responses to other objects. These settings can be found in the "BaseEngine.ini" file under the "Config" folder of the plugin. Additionally, they are available at the bottom of the page, [here](#baseengineini).  
If you enter these manually, they should be placed inside the "DefaultEngine.ini" config file in your project.

# Plugin Configuration Settings

## Physical Materials

**DefaultPhysicalMaterial** : `FName`  
**Default Value:** `"PhysMat.Concrete"`  
**Description**: The fallback material tag to be used when the physical material cannot be determined from a hit result.  
Though stored as an FName, this really points to a gameplay tag.

*WIP*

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
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Acrylic.Acrylic",PhysMatProperties=(MaterialName="Acrylic",GameplayTag=(TagName="PhysMat.Acrylic"),Density=1.180000,FractureToughness=1.000000,UltimateTensileStrength=75.000000,YieldStrength=70.000000,CompressiveStrength=80.000000,ShearStrength=70.000000,PoissonsRatio=0.350000,YoungsModulus=2.700000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType1,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Aluminum.Aluminum",PhysMatProperties=(MaterialName="Aluminum",GameplayTag=(TagName="PhysMat.Aluminum"),Density=2.700000,FractureToughness=27.000000,UltimateTensileStrength=200.000000,YieldStrength=120.000000,CompressiveStrength=120.000000,ShearStrength=70.000000,PoissonsRatio=0.330000,YoungsModulus=69.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType2,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Asphalt.Asphalt",PhysMatProperties=(MaterialName="Asphalt",GameplayTag=(TagName="PhysMat.Asphalt"),Density=2.300000,FractureToughness=0.500000,UltimateTensileStrength=300.000000,YieldStrength=200.000000,CompressiveStrength=15.000000,ShearStrength=0.300000,PoissonsRatio=0.300000,YoungsModulus=1.500000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType3,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Bone.Bone",PhysMatProperties=(MaterialName="Bone",GameplayTag=(TagName="PhysMat.Bone"),Density=2.000000,FractureToughness=3.000000,UltimateTensileStrength=155.000000,YieldStrength=100.000000,CompressiveStrength=100.000000,ShearStrength=40.000000,PoissonsRatio=0.300000,YoungsModulus=1.800000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType4,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Brass.Brass",PhysMatProperties=(MaterialName="Brass",GameplayTag=(TagName="PhysMat.Brass"),Density=8.500000,FractureToughness=1.500000,UltimateTensileStrength=530.000000,YieldStrength=375.000000,CompressiveStrength=350.000000,ShearStrength=220.000000,PoissonsRatio=0.330000,YoungsModulus=125.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType5,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Brick.Brick",PhysMatProperties=(MaterialName="Brick",GameplayTag=(TagName="PhysMat.Brick"),Density=2.000000,FractureToughness=0.500000,UltimateTensileStrength=20.000000,YieldStrength=10.000000,CompressiveStrength=15.000000,ShearStrength=10.000000,PoissonsRatio=0.200000,YoungsModulus=15.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType6,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/CarbonFiber.CarbonFiber",PhysMatProperties=(MaterialName="CarbonFiber",GameplayTag=(TagName="PhysMat.CarbonFiber"),Density=1.700000,FractureToughness=20.000000,UltimateTensileStrength=5250.000000,YieldStrength=3500.000000,CompressiveStrength=400.000000,ShearStrength=300.000000,PoissonsRatio=0.300000,YoungsModulus=430.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType7,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/CastIron.CastIron",PhysMatProperties=(MaterialName="CastIron",GameplayTag=(TagName="PhysMat.CastIron"),Density=7.200000,FractureToughness=4.000000,UltimateTensileStrength=590.000000,YieldStrength=420.000000,CompressiveStrength=650.000000,ShearStrength=370.000000,PoissonsRatio=0.300000,YoungsModulus=170.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType8,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Ceramic.Ceramic",PhysMatProperties=(MaterialName="Ceramic",GameplayTag=(TagName="PhysMat.Ceramic"),Density=2.750000,FractureToughness=5.000000,UltimateTensileStrength=200.000000,YieldStrength=184.615372,CompressiveStrength=800.000000,ShearStrength=350.000000,PoissonsRatio=0.250000,YoungsModulus=200.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType9,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Concrete.Concrete",PhysMatProperties=(MaterialName="Concrete",GameplayTag=(TagName="PhysMat.Concrete"),Density=2.300000,FractureToughness=0.500000,UltimateTensileStrength=140.000000,YieldStrength=20.000000,CompressiveStrength=30.000000,ShearStrength=20.000000,PoissonsRatio=0.200000,YoungsModulus=25.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType10,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Copper.Copper",PhysMatProperties=(MaterialName="Copper",GameplayTag=(TagName="PhysMat.Copper"),Density=8.900000,FractureToughness=1.500000,UltimateTensileStrength=210.000000,YieldStrength=70.000000,CompressiveStrength=210.000000,ShearStrength=120.000000,PoissonsRatio=0.340000,YoungsModulus=130.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType11,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Drywall.Drywall",PhysMatProperties=(MaterialName="Drywall",GameplayTag=(TagName="PhysMat.Drywall"),Density=0.750000,FractureToughness=1.100000,UltimateTensileStrength=50.000000,YieldStrength=45.454544,CompressiveStrength=1.500000,ShearStrength=1.500000,PoissonsRatio=0.300000,YoungsModulus=1.500000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType12,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Flesh.Flesh",PhysMatProperties=(MaterialName="Flesh",GameplayTag=(TagName="PhysMat.Flesh"),Density=1.100000,FractureToughness=0.007000,UltimateTensileStrength=27.000000,YieldStrength=5.000000,CompressiveStrength=6.000000,ShearStrength=0.300000,PoissonsRatio=0.000600,YoungsModulus=0.430000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType13,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Glass.Glass",PhysMatProperties=(MaterialName="Glass",GameplayTag=(TagName="PhysMat.Glass"),Density=2.500000,FractureToughness=0.850000,UltimateTensileStrength=100.000000,YieldStrength=92.307686,CompressiveStrength=1500.000000,ShearStrength=35.000000,PoissonsRatio=0.250000,YoungsModulus=70.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType14,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/HardenedSteel.HardenedSteel",PhysMatProperties=(MaterialName="HardenedSteel",GameplayTag=(TagName="PhysMat.HardenedSteel"),Density=7.800000,FractureToughness=40.000000,UltimateTensileStrength=1300.000000,YieldStrength=1100.000000,CompressiveStrength=1250.000000,ShearStrength=850.000000,PoissonsRatio=0.300000,YoungsModulus=200.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType15,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/HardPlastic.HardPlastic",PhysMatProperties=(MaterialName="HardPlastic",GameplayTag=(TagName="PhysMat.HardPlastic"),Density=1.200000,FractureToughness=1.400000,UltimateTensileStrength=70.000000,YieldStrength=60.000000,CompressiveStrength=80.000000,ShearStrength=70.000000,PoissonsRatio=0.370000,YoungsModulus=2.400000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType16,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Hardwood.Hardwood",PhysMatProperties=(MaterialName="Hardwood",GameplayTag=(TagName="PhysMat.Hardwood"),Density=0.600000,FractureToughness=0.600000,UltimateTensileStrength=60.000000,YieldStrength=40.000000,CompressiveStrength=45.000000,ShearStrength=20.000000,PoissonsRatio=0.300000,YoungsModulus=12.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.100000,SurfaceType=SurfaceType17,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Ice.Ice",PhysMatProperties=(MaterialName="Ice",GameplayTag=(TagName="PhysMat.Ice"),Density=0.900000,FractureToughness=0.200000,UltimateTensileStrength=1.500000,YieldStrength=1.500000,CompressiveStrength=2.000000,ShearStrength=0.300000,PoissonsRatio=0.330000,YoungsModulus=9.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType18,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Kevlar.Kevlar",PhysMatProperties=(MaterialName="Kevlar",GameplayTag=(TagName="PhysMat.Kevlar"),Density=1.440000,FractureToughness=15.000000,UltimateTensileStrength=3620.000000,YieldStrength=2750.000000,CompressiveStrength=150.000000,ShearStrength=25.000000,PoissonsRatio=0.350000,YoungsModulus=120.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType19,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Lead.Lead",PhysMatProperties=(MaterialName="Lead",GameplayTag=(TagName="PhysMat.Lead"),Density=11.300000,FractureToughness=10.000000,UltimateTensileStrength=17.000000,YieldStrength=14.000000,CompressiveStrength=12.000000,ShearStrength=4.500000,PoissonsRatio=0.440000,YoungsModulus=16.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType20,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Limestone.Limestone",PhysMatProperties=(MaterialName="Limestone",GameplayTag=(TagName="PhysMat.Limestone"),Density=2.710000,FractureToughness=0.600000,UltimateTensileStrength=8.000000,YieldStrength=7.384615,CompressiveStrength=125.000000,ShearStrength=30.000000,PoissonsRatio=0.250000,YoungsModulus=40.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType21,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Paper.Paper",PhysMatProperties=(MaterialName="Paper",GameplayTag=(TagName="PhysMat.Paper"),Density=0.600000,FractureToughness=0.500000,UltimateTensileStrength=30.000000,YieldStrength=26.239067,CompressiveStrength=30.000000,ShearStrength=12.000000,PoissonsRatio=0.430000,YoungsModulus=3.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType22,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Plastic.Plastic",PhysMatProperties=(MaterialName="Plastic",GameplayTag=(TagName="PhysMat.Plastic"),Density=0.950000,FractureToughness=1.000000,UltimateTensileStrength=20.000000,YieldStrength=20.000000,CompressiveStrength=25.000000,ShearStrength=22.500000,PoissonsRatio=0.400000,YoungsModulus=1.500000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType23,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Polystyrene.Polystyrene",PhysMatProperties=(MaterialName="Polystyrene",GameplayTag=(TagName="PhysMat.Polystyrene"),Density=1.050000,FractureToughness=0.500000,UltimateTensileStrength=38.000000,YieldStrength=45.000000,CompressiveStrength=0.500000,ShearStrength=30.000000,PoissonsRatio=0.330000,YoungsModulus=3.500000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType24,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Rubber.Rubber",PhysMatProperties=(MaterialName="Rubber",GameplayTag=(TagName="PhysMat.Rubber"),Density=1.200000,FractureToughness=0.200000,UltimateTensileStrength=25.000000,YieldStrength=15.000000,CompressiveStrength=5.000000,ShearStrength=30.000000,PoissonsRatio=0.500000,YoungsModulus=0.200000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType25,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Softwood.Softwood",PhysMatProperties=(MaterialName="Softwood",GameplayTag=(TagName="PhysMat.Softwood"),Density=0.500000,FractureToughness=0.500000,UltimateTensileStrength=60.000000,YieldStrength=30.000000,CompressiveStrength=30.000000,ShearStrength=20.000000,PoissonsRatio=0.300000,YoungsModulus=11.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType26,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Steel.Steel",PhysMatProperties=(MaterialName="Steel",GameplayTag=(TagName="PhysMat.Steel"),Density=7.800000,FractureToughness=30.000000,UltimateTensileStrength=690.000000,YieldStrength=590.000000,CompressiveStrength=660.000000,ShearStrength=450.000000,PoissonsRatio=0.300000,YoungsModulus=200.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType27,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/Titanium.Titanium",PhysMatProperties=(MaterialName="Titanium",GameplayTag=(TagName="PhysMat.Titanium"),Density=4.500000,FractureToughness=6.000000,UltimateTensileStrength=900.000000,YieldStrength=800.000000,CompressiveStrength=900.000000,ShearStrength=600.000000,PoissonsRatio=0.340000,YoungsModulus=116.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType28,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
+PhysMats=(PhysicalMaterial="/TerminalBallistics/PhysicalMaterials/TungstenCarbide.TungstenCarbide",PhysMatProperties=(MaterialName="TungstenCarbide",GameplayTag=(TagName="PhysMat.TungstenCarbide"),Density=15.000000,FractureToughness=10.000000,UltimateTensileStrength=2600.000000,YieldStrength=2400.000000,CompressiveStrength=2500.000000,ShearStrength=2200.000000,PoissonsRatio=0.250000,YoungsModulus=650.000000,CoefficientOfFriction=0.200000,Viscosity=0.000000,StrainRateFactor=1.500000,SurfaceType=SurfaceType29,RicochetProperties=(bAllowRicochets=True,bLimitRicochetAngle=False,bAddRicochetRandomness=False,bProbabilityOverridesMaterialCalculations=False,RicochetAngleCutoff=80.000000,RicochetProbability=1.000000),bIsFluid=False,bIsParticulate=False,bUseCustomRicochetProperties=False))
EnvironmentData=(WorldAltitude=0.000000,WorldTemperature=10.000000,WorldHumidity=0.500000)
ProjectileTraceChannel=ECC_GameTraceChannel10
DefaultDragComplexity=ATMOSPHERIC
DefaultSimType=Realtime
```
