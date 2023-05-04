# Plugin API

## Enums

#### ETBProjectileSimulationType
An enum for the type of projectile simulation.

| Name     | Description                      | Default value |
|----------|----------------------------------|---------------|
| Default  | Uses the physics engine to move the projectile over time. | N/A |
| Instant  | Instantly moves the projectile to the hit location.     | N/A |
| Realtime | Uses the physics engine to move the projectile over time, but with an added velocity boost to account for lost time. | N/A |

#### ETBPenetrationComplexity
An enum for the complexity of the penetration calculation.

| Name     | Description | Default value |
|----------|-------------|---------------|
| Simplfied | Unimplemented | N/A |
| Complex  | Uses the physical properties of the projectile and the impacted object to calculate penetration. | N/A |

#### ETBBallisticsDebugType
Used to enable different debug visualizations for ballistics.

| Name           | Description                         | Default value |
|----------------|-------------------------------------|---------------|
| None           | No debugging                        | 0             |
| DrawDebugTrace | Draws a debug trace for the bullet.  | 2             |
| PrintDebugInfo | Prints the debug information to log. | 4             |

#### EExitCodeLogLevel
Determines the type of exit codes that are logged.

| Name    | Description                         | Default value |
|---------|-------------------------------------|---------------|
| None    | No logging                          | 0             |
| Error   | Log only error messages             | 1             |
| Verbose | Log error and verbose messages      | 2             |

#### EExitCodeLogFilter
Determines which tasks should have their exit code logged.

| Name             | Description                         | Default value |
|------------------|-------------------------------------|---------------|
| BulletTasks      | Only log the bullet tasks           | 0             |
| ProjectileTasks  | Only log the projectile tasks       | 1             |
| Both             | Log both the bullet and projectile tasks | 2       |

#### ETBDragComplexity
Levels of drag complexity.

| Name     | Description | Default value |
|----------|-------------|---------------|
| DEFAULT  | Uses the default drag settings. | N/A |
| BASIC    | Uses the basic drag model.     | N/A |
| ATMOSPHERIC | Accounts for the effects of altitude on drag. | N/A |
| WIND | Accounts for the effects of wind on drag. | N/A |
| WIND3D | Accounts for the effects of 3D wind on drag. | N/A |
| COMPLEX  | Uses a complex drag model.     | N/A |

#### ETBGModel
Contains supported drag models.

| Name    | Description         | Default value |
|---------|---------------------|---------------|
| None    | Hidden              | N/A           |
| G1      | Uses the G1 model.  | N/A           |
| G7      | Uses the G7 model.  | N/A           |

#### ETBBulletVariation
Contains bullet variations.

| Name     | Description     | Default value |
|----------|-----------------|---------------|
| AP       | Armor Piercing  | N/A           |
| SUBSONIC | Subsonic        | N/A           |
| FMJ      | Full Metal Jacket | N/A         |
| HOLLOW   | Hollow Point    | N/A           |
| TRACER   | Tracer          | N/A           |
| INCEND   | Incendiary      | N/A           |
| FRANGIBLE | Frangible      | N/A           |

#### ETBPressureUnit
Different units used to quantify pressure.  
| Name | Description | Default Value |
|------|-------------|---------------|
| UNIT_PA | Pascals (Pa) | 0 |
| UNIT_KPA | Kilopascals (KPa) | 1 |
| UNIT_MPA | Megapascals (MPa) | 2 |
| UNIT_GPA | Gigapascals (GPa) | 3 |
| UNIT_PSI | Pounds per Square Inch (psi) | 10 |
| UNIT_ATM | Atmospheres (Atm) | 11 |

For the metric units, if "n" is the underlying value of the enum value, the formula "p * 10^3n" will convert a pressure "p" into pascals. For example:

```cpp
double NewPressureInPascals = OldPressure * pow(10.0, 3.0 * (uint8)OldPressureUnit);