# Plugin API
This is by no means an exhaustive list, and focuses mainly on blueprint exposed and commonly used data types.

## Enums
### Blueprint Exposed
#### ETBProjectileSimulationType
An enum for the type of projectile simulation.

| Name     | Description                      | Value |
|----------|----------------------------------|---------------|
| Default  | Uses the value set in configuration, or Realtime if it does not exist. | - |
| Instant  | - | - |
| Realtime | - | - |

#### ETBPenetrationComplexity
An enum for the complexity of the penetration calculation.

| Name     | Description | Value |
|----------|-------------|---------------|
| Simplfied | Unimplemented | - |
| Complex  | Uses the physical properties of the projectile and the impacted object to calculate penetration. | - |

#### ETBBallisticsDebugType
Used to enable different debug visualizations for ballistics.  
This is used as a "BitFlag" type enum in the editor.

| Name           | Description                         | Value |
|----------------|-------------------------------------|---------------|
| None           | No debugging                        | 0             |
| DrawDebugTrace | Draws a debug trace for the bullet.  | 2             |
| PrintDebugInfo | Prints the debug information to log. | 4             |

#### EExitCodeLogLevel
Determines the type of exit codes that are logged.

| Name    | Description                         | Value |
|---------|-------------------------------------|---------------|
| None    | No logging                          | 0             |
| Error   | Log only error messages             | 1             |
| Verbose | Log error and verbose messages      | 2             |

#### EExitCodeLogFilter
Determines which tasks should have their exit code logged.

| Name             | Description                         | Value |
|------------------|-------------------------------------|---------------|
| BulletTasks      | Only log the bullet tasks           | 0             |
| ProjectileTasks  | Only log the projectile tasks       | 1             |
| Both             | Log both the bullet and projectile tasks | 2       |

#### ETBDragComplexity
Levels of drag complexity.  

| Name     | Description | Value |
|----------|-------------|---------------|
| DEFAULT  | Uses the default drag settings. | - |
| BASIC    | Uses the basic drag model.     | - |
| ATMOSPHERIC | Accounts for the effects of altitude on drag. | - |
| WIND | Accounts for the effects of wind on drag. | - |
| WIND3D | Accounts for the effects of 3D wind on drag. | - |
| COMPLEX  | Uses a complex drag model.     | - |

#### ETBGModel
Contains supported drag models.

| Name    | Description         | Value |
|---------|---------------------|---------------|
| None    | Hidden              | - |
| G1      | Uses the G1 model.  | - |
| G7      | Uses the G7 model.  | - |

#### ETBBulletVariation
Contains bullet variations.

| Name     | Description     | Value |
|----------|-----------------|---------------|
| AP       | Armor Piercing  | - |
| SUBSONIC | Subsonic        | - |
| FMJ      | Full Metal Jacket | - |
| HOLLOW   | Hollow Point    | - |
| TRACER   | Tracer          | - |
| INCEND   | Incendiary      | - |
| FRANGIBLE | Frangible      | - |

#### ETBPressureUnit
Different units used to quantify pressure.  
| Name | Description | Value |
|------|-------------|---------------|
| UNIT_PA | Pascals (Pa) | 0 |
| UNIT_KPA | Kilopascals (KPa) | 1 |
| UNIT_MPA | Megapascals (MPa) | 2 |
| UNIT_GPA | Gigapascals (GPa) | 3 |
| UNIT_PSI | Pounds per Square Inch (psi) | 10 |
| UNIT_ATM | Atmospheres (Atm) | 11 |

For the metric units, if "n" is the underlying value of the enumeration, the formula p x 10<sup>3n</sup> will convert a pressure "p" into pascals. For example:

```cpp
double NewPressureInPascals = OldPressure * pow(10.0, 3.0 * (uint8)OldPressureUnit);
```
#### ETBProjectileSize
Projectile Size
| Name | Description | Value |
|--------|---------------|-----------------|
| Small | Small Projectile | - |
| Medium | Medium Projectile | - |
| Large | Large Projectile | - |

### C++ Only
#### SimTaskExitCode
Exit Code for bullet/projectile simulation tasks describing the reason for termination.  
| Name | Description | Value |
|--------|---------------|-----------------|
| OTHER | Other Exit Code | 0 |
| TIME_LIMIT | Time Limit Reached | 1 |
| ZERO_VELOCITY | Zero Velocity | 2 |
| ITERATION_LIMIT | Iteration Limit Reached | 3 |
| NO_EXIT | No Exit Code | 9 |
| INVALID_PROJECTILE | Invalid Projectile | 10 |
| EARLY_TERMINATION | Task Terminated Early | 11 |
| INVALID_DURATION | Invalid Duration | 12 |


#### ETBThreadTaskAffinity
Type of tasks a thread prefers
| Name | Description | Value |
|--------|---------------|-----------------|
| NONE | No Affinity | - |
| BULLET_TASK | Bullet Simulation Task | - |
| PROJECTILE_TASK | Projectile Simulation Task | - |
| OTHER | Other Task | - |


#### ETBThreadTaskOverflowType
Thread Task Overflow Type
| Name | Description | Value |
|--------|---------------|-----------------|
| Restrict | Restrict Task Overflows | - |
| Allow | Allow Task Overflows | - |
| CreateNew | Create New Task | - |

## Structs
### Blueprint Exposed
#### FEnvironmentData
Struct used to describe various properties of the world environment.  
Attributes:
| Specifiers | Type | Name | Default Value | Description |
|------------|------|------|---------|-------------|
| public | double | WorldAltitude | 0.0 | Altitude of the world at Z=0 (meters) |
| public | double | WorldTemperature | 10.0 | Temperature of the world at Z=0 (celsius) |
| public | double | WorldHumidity | 0.5 | Relative Humidity of the world at Z=0 (%) |


### FTBPhysMatMapping
Provides a mapping between a surface type, physical material asset, and gameplay tag.  
Attributes:
| Specifiers | Type | Name |
|------------|------|------|
| public | FGameplayTag | Tag |
| public | TEnumAsByte\<EPhysicalSurface\> | SurfaceType |
| public | TSoftObjectPtr\<UPhysicalMaterial\> | PhysicalMaterial |
| protected | FTBPhysMatMapping | DefaultMapping |


### FTBPhysicalSurfaceMappings
Provides a mapping between material names, surface types, physical materials, and gameplay tags.  
Attributes:
| Specifiers | Type | Name | Description |
|------------|------|------|-------------|
| public | bool | bOverwriteConfig | Will attempt to add all of the preset surface types to the project. Use with caution. |
| public | TMap\<FName, [FTBPhysMatMapping](#ftbphysmatmapping)\> | Mappings | |


#### FTBProjectileFlightData
Struct used to keep track of position, velocity, and acceleration of a projectile.  
Values are stored with unreal units for length (cm, cm/s, cm/s^2). Use the appropriate getters/setters when using meters.
Attributes:
| Specifiers | Type | Name |
|------------|------|------|
| public | FVector | Location |
| public | FVector | Velocity |
| public | FVector | Acceleration |

Member functions:
| Return Type| Signature | Access Specifier | Notes |
|------------|-----------|------------------|-------|
| void | `inline void SetLocation(const FVector& NewLocation)` | public | - |
| void | `inline void SetLocationMeters(const FVector& NewLocation)` | public | Same as "SetLocation", but the input value is in meters not cm. |
| FVector | `inline FVector GetLocationMeters() const` | public | Returns Location in meters. |
| void | `inline FVector SetVelocity(const FVector& NewVelocity)` | public | Sets new velocity (cm/s) |
| void | `inline void SetVelocityMeters(const FVector& NewVelocity)` | public | Sets new velocity (m/s) |
| FVector | `inline FVector GetVelocityMeters() const` | public | Returns Velocity in m/s |
| void | `inline void SetAcceleration(const FVector& NewAcceleration` | public | Sets new acceleration (cm/s<sup>2</sup>) |
| void | `inline void SetAccelerationMeters(const FVector& NewAcceleration` | public | Sets new acceleration (m/s<sup>2</sup>) |
| FVector | `inline FVector GetAccelerationMeters() const` | public | Returns acceleration in (m/s<sup>2</sup>) |

- TIsPODType : true
- WithSerializer : true
- WithStructuredSerializer : true
- WithNetSerializer : true
- WithNetSharedSerialization : true

#### FTBLaunchParams
Parameters used to launch a bullet/projectile.  
Attributes:
| Type | Name | Default Value | Notes |
|------|------|---------------|-------|
| double | ProjectileSpeed | 360.0 | Speed of the Projectile (m/s) |
| double | EffectiveRange | 150.0 | Effective range (m). This controls roughly how far the Projectile can travel. |
| FTBLocationAndDirection | FireTransform | - | Where the Projectile is being fired from, and which direction it is pointing. |
| TArray\<TObjectPtr\<AActor\>\> | ToIgnore | - | Actors to ignore when checking for collision. |
| TArray\<EObjectTypeQuery\> | ObjectTypes | [DefaultCollisionQueryTypes](../API) | - |
| TEnumAsByte\<ECollisionChannel\> | TraceChannel | ECC_GameTraceChannel10 | TraceChannel to use when checking for collision. |
| uint8 | IgnoreOwner | true | Whether or not to ignore the "Owner" actor. |
| TObjectPtr\<AActor\> | Owner | - | The "owner" of this projectile. |

- WithNetSerializer : true

#### FTBLaunchData
Contains launch params as well as the id of the projectile to be launched.  
| Type | Name |
|------|------|
| FTBLaunchParams | LaunchParams |
| int | Id |
| int32 | DebugType |

***More To Come***