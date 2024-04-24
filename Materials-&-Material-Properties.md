# Physical Materials
In Unreal Engine, the physical properties of an object are controlled by a [Physical Material](https://dev.epicgames.com/documentation/en-us/unreal-engine/physical-materials-in-unreal-engine) asset. These can be assigned to a material/material instance, or directly to an object.  
While the Physical Material assets allow for the assignment of basic material properties to aid with physics simulation, they are not suitable for complex tasks like stress/strain analysis or failure prediction. As such, Terminal Ballistics uses a different data structure to hold material properties, the `FPhysMatProperties` struct. For brevity I will be referring to instances of these as a "PhysMat".  
<details>
<summary>FPhysMatProperties Struct Members</summary>

| Name| Type | Units |
|------|------|:-----:|
| MaterialName | FName |
| GameplayTag | FGameplayTag |
| Density | float | $\text{g/cm}^3$ |
| FractureToughness | float | $\text{MPa - m}^{0.5}$ |
| UltimateTensileStrength | float | MPa |
| CompressiveStrength | float | MPa |
| ShearStrength | float | MPa |
| PoissonsRatio | float |
| YoungsModulus | float | GPa |
| CoefficientOfFriction | float |
| Viscosity | float | $\text{m}^2\cdot\text{s}^{-1}$ |
| StrainRateFactor | float |
| SurfaceType | TEnumAsByte\<EPhysicalSurface\> |
| RicochetProperties | FTBRicochetProperties |
| bIsFluid | uint8 |
| bIsParticulate | uint8 |
| bUseCustomRicochetProperties | uint8 |
</details>

Since there is no reason to prohibit the use of standard Physical Materials, Terminal Ballistics instead allows for a mapping between a Physical Material asset and a PhysMat, along with a gameplay tag. This takes the form of an array of [`FTBPhysMatMapping`](../wiki/API#ftbphysmatmapping) structs, which store a Physical Material asset and a PhysMat.  
Additionally, the base Physical Material class is extended by the `UTBPhysicalMaterialWithTags` class which can be used in place of a normal Physical Material but also allows for a Gameplay Tag and material name to be specified. The use of these assets, of any similar child classes of `UPhysicalMaterial` which implement `IGameplayTagAssetInterface` allow for fast lookup of material properties using specified Gameplay Tag which is uniquely linked to a PhysMat.  

These mappings can easily be edited in the plugin settings, which are located in the "Plugins" section of the "Project Settings".  

# Accessing Material Properties
While the mappings between Physical Materials and PhysMats are laid out in the plugin configuration, they are utilized and exposed at runtime by a singleton object called the PhysMatManager (`UTBPhysMatManager`). This class is responsible for performing material lookups, retrieving material properties from hit results, and even allowing for runtime modification of mappings.  
This class can be accessed with Blueprint scripting using the `GetPhysMatManager` function, or in C++ via `UTBPhysMatManager::Get();`
<details>
<summary>PhysMatManager API</summary>

| Function | Comment | Blueprint Exposure|
|:---|:---|:---:|
| `static UTBPhysMatManager& Get()` | Getter for the PhysMatManager singleton. | C++ Only |
| `static UTBPhysMatManager* GetPhysMatManager()` | Blueprint getter for the PhysMatManager. Belongs to the `UPhysMatManagerBPLibrary` class. | ✔️ |
| `FPhysMatProperties GetFromTag(const FGameplayTag& Tag) const` | Returns the PhysMat corresponding to the given gameplay tag | C++ Only |
| `FPhysMatProperties GetFromTag(const FGameplayTag& Tag, bool& Success) const` | Returns the PhysMat corresponding to the given gameplay tag | | ✔️ |
| `FPhysMatProperties GetFromSurfaceType(TEnumAsByte<EPhysicalSurface> SurfaceType, bool& Success) const` | Returns the PhysMat corresponding to the given surface type | ✔️ |
| `FPhysMatProperties GetFromPhysicalMaterial(UPhysicalMaterial* Material, bool& Success) const` | Returns the PhysMat corresponding to the given material | C++ Only |
| `FPhysMatProperties GetFromHitResult(const FHitResult& HitResult) const` | Returns the PhysMat corresponding to the given hit result | C++ Only |
| `FPhysMatProperties GetFromPhysMatWithTags(const UTBPhysicalMaterialWithTags* Material, bool& Success) const` | Returns the PhysMat corresponding to the given hit result | ✔️ |
| `bool ImplementsDynamicMaterialPropertyManager(UObject* Object) const` | Determines whether or not the given object implements `ITBDynamicMaterialPropertyManager` | ✔️ |
| `bool AddEntry(const FGameplayTag& Tag, const FPhysMatProperties& Properties)` | Attempts to add a new mapping. Will return false if it already exists | ✔️ |
| `bool UpdateEntry(const FGameplayTag& Tag, const FPhysMatProperties& NewProperties)` | Attempts to update an existing mapping. Will return false if that mapping does not exist | ✔️ |
| `void AddOrUpdateEntry(const FGameplayTag& Tag, const FPhysMatProperties& Properties)` | Adds a new mapping, or updates an existing one | ✔️ |
| `TArray<FPhysMatProperties> GetAllMaterials() const` | Returns all registered PhysMats | ✔️ |
| `TEnumAsByte<EPhysicalSurface> GetSurfaceTypeFlesh() const` | Helper to return the surface type associated with "Flesh" | ✔️ |
| `TEnumAsByte<EPhysicalSurface> GetSurfaceTypeBone() const` | Helper to return the surface type associated with "Bone" | ✔️ |
| `bool Contains(const FGameplayTag& Tag) const` | Returns true if any PhysMat uses the given gameplay tag | ✔️ |
| `bool Contains(const EPhysicalSurface SurfaceType) const` | Returns true if any PhysMat uses the given surface type | C++ Only |
| `bool Contains(const UPhysicalMaterial* PhysicalMaterialAsset) const` | Returns true if any PhysMat uses the given Physical Material | C++ Only |
| `const TMap<FGameplayTag, FPhysMatProperties> GetMap()` | Returns all mappings | ✔️ |
| `FGameplayTag GetKey(const FPhysMatProperties& Properties, bool& Found) const` | Attempts to retrieve the gameplay tag associated with the given PhysMat | ✔️ |
| `UPhysicalMaterial* GetPhysicalMaterialForPhysMat(const FPhysMatProperties& Properties) const` | Attempts to retrieve the UPhysicalMaterial asset associated with the given PhysMat. Will return nullptr if one cannot be located | ✔️ |
| `static FTBPresetMaterialProperties GetPropertiesForPresets()` | Get the hardcoded preset PhysMats | C++ Only |
| `void CallOrRegister_OnInitialized(FSimpleMulticastDelegate::FDelegate&& Delegate)`* | Registers a delegate to be called when the PhysMatManager is initialized. If it is already initialized, that delegate is immediately called | C++ Only |
| `void SetToDefaults()` | Resets mappings to the hardcoded presets | C++ Only |  

*`FSimpleMulticastDelegate::FDelegate` is equivalent to `TDelegate<void>`
</details>

# Dynamic Material Properties
In some cases it may be desirable for an object to report different material properties based on the location of a hit or various other factors such as the amount of damage it has sustained. Dynamically providing material properties separately from the standard Physical Material method can be achieved by implementing the `ITBDynamicMaterialPropertyManager` interface.  
This interface allows for an arbitrary PhysMat to be returned based on an `FHitResult` with the `GetMaterialProperties` function, which is called when an object is struck by a projectile.  
Additionally, this interface provides an "OnDamaged" function, which is called after projectile impact or penetration.  
<details>
<summary>OnDamaged</summary>

| Parameter | Comment |
|-----------|---------|
| bYielded | Whether or not the damage event caused material failure (yielding) |
| ImpartedEnergy | Amount of energy imparted during damage event (J) |
| HitResult | HitResult instigating this damage event | 
```c++
void OnDamaged(const bool bYielded, const double ImpartedEnergy, const FHitResult& HitResult)
```
</details>