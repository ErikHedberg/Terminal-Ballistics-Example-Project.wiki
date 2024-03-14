![Icon248](https://user-images.githubusercontent.com/13501941/235820748-6e8cdca1-39d9-4826-bf88-950c143bd0bd.png)
# Overview

[Terminal Ballistics](https://www.unrealengine.com/marketplace/en-US/product/db6020bf42c840a89c24968132f092a4/) is a code-plugin for Unreal Engine that implements ballistic simulation in a user-friendly, configurable manner.

The aim of this plugin is to allow anyone to integrate complex and realistic ballistics into their project, regardless of skill level. From simple to use blueprint nodes to in depth functions, there's something for everyone, beginner or expert.  
Choose from a set of built-in calibrated bullets or create your own using a simple to use data asset driven system with plenty of options to choose from.



*Current material penetration calculations are based primarily on material fracture and yield failure. The current system may yield unexpected results with objects greater than 20cm in thickness or low Young's Moduli*
## Quick-Start
### Basic Requirements
- Unreal Engine (5.1+)*
- *Optional:* A project using an engine version compatible with this plugin (5.1+)*
  - If you do not already have one or wish to start fresh, you can download the example project for your preferred engine version from [here](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/wiki/Example-Project-Links).
- The Terminal Ballistics plugin  

*While UE 5.0 is also compatible, it is no longer being actively maintained.

### Installation
Once you have a project ready, open it in the Unreal Engine Editor.
1. Open the "Plugins" menu and enable the "Terminal Ballistics" plugin.
2. Restart the editor.
3. Open the "Project Settings" menu.
  - Check the engine configuration
    - Navigate to the "Collision" section and ensure all surface types are set up properly.
    - Navigate to the "Physics" section and ensure the "Projectile" trace channel is configured so that bullets interact correctly with other objects.
    - See [Default Engine Configuration](../wiki/Configuration#default-engine-configuration) for more information.
  - Finally, navigate to the "Terminal Ballistics" section, which contains the plugin specific configuration settings.
    - Ensure settings are configured to your preferences and that surfaces are mapped correctly.
    - See [Plugin Configuration Settings](../wiki/Configuration#plugin-configuration-settings) for more information.

That's it, you're ready to go!

A readthrough of the [plugin configuration settings](../wiki/Configuration#plugin-configuration-settings) is highly recommended, and some useful console commands can be found [here](../wiki/Configuration#console-variables) as well.

______
### Terminal Ballistics Subsystem
The Terminal Ballistics Subsystem is a Tickable World Subsystem which shares the lifetime of the game world and exists on the server, client, or both depending on the value of the SimulationNetMode setting in the Terminal Ballistics configuration. For more information regarding networking and replication, visit [Networking](../wiki/Networking)  
This subsystem is the hub through which you can add, remove, and fire both projectiles and bullets. Nearly all functions within are thread-safe, unless otherwise specified.  
The basic overview of the subsystem is this:
- Projectiles and bullets can be added, where they will be assigned Ids
- When directed, the subsystem will launch a projectile/bullet with the provided Id using the given launch parameters
- If a projectile/bullet has finished simulating or the user wishes for it to be removed, it will be removed from the subsystem and be deleted.

There are two distinct types of simulated projectiles:
- Projectile
  - Described by the "FProjectile" struct, this represents a simple projectile in the shape of a capsule.
- Bullet
  - The main focus of the plugin, these represent bullets and include properties relating to their ballistic performance such as their sectional density and ballistic coefficient.  
Currently, only G1 and G7 ballistic coefficients are supported.  
Bullets are stored as data assets of the type "UBulletDataAsset" in the content browser.
  - Internal bullet representations:
    - FTBBullet: The actual bullet struct.
    - BulletPointer: Globally scoped type alias `typedef TSharedPtr<FTBBullet> BulletPointer;`
    - BulletPointerUnique: Globally scoped type alias `typedef TUniquePtr<FBTBullet> BulletPointerUnique;`
______
### Adding and Firing Projectiles
#### Launch Params
When you want to actually fire or "launch" a bullet/projectile, you'll need to tell it where to go. That's what the [LaunchParams](API#ftblaunchparams) struct is for.  

![FTBLaunchParams](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/d6348c90-256f-497f-b745-d236420f19f2)  
I won't cover all of the details here as they are listed in the API page linked above, but here are some of the important ones.

- **<ins>Projectile Speed:</ins> (m/s)** This is how fast the projectile will be travelling when it is launched. Keep in mind that this value is in m/s, while unreal has the centimeter as its unit. You can easily convert cm/s to m/s by diving the speed value by 100.  
- **<ins>Effective Range:</ins> (meters)** Roughly how far you expect your projectile to be able to travel. This value is multiplied by 3 for the simulation just to be on the safe side.  
- **<ins>Fire Location:</ins>** Where the projectile should be launched from. This should be given in world-space coordinates, no unit conversions required.  
- **<ins>Fire Direction:</ins>** The direction that the projectile should be launched in. 

#### Method 1: Using the Blueprint Graph
_Most nodes will require an actor to serve as the projectile's "owner", so be sure that you can provide one._  
To add a bullet or projectile, simple use the "Add Bullet" or "Add Projectile" nodes respectively.
When adding a bullet/projectile, you will be given it's Id. This is effectively a reference to the bullet/projectile within the subsystem, so you shouldn't discard it.

To remove a bullet/projectile from the subsystem, simply pass in the appropriate Id you obtained earlier into the "Remove Bullet" or "Remove Projectile" nodes.

Launching is almost identical, but you will also need to provide additional information about where to launch from, the launch velocity, etc...

If you would like to immediately launch a bullet/projectile instead of adding it and then launching it at some later point in time, you can make use of the "Add And Fire Bullet" or "Add And Fire Projectile" nodes.  
![AddAndFire Nodes](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/5e221f85-3d09-428c-a259-f1432304e414)

##### Adding in bulk
Adding and launching multiple projectiles at once can be achieved using the "Add Projectiles" node and the "Add And Fire Projectiles node. This works exactly the same as the previous examples, however these functions take in __arrays__ of information as parameters.  
Currently bullets are not supported for bulk operations.  
Note: You may notice multiple versions of these nodes, one is a member of the subsystem, while the other is a static function. Both do the same thing. 

#### Method 2: C++
Relevant classes and includes:
- `UTerminalBallisticsSubsystem` : `#include "Subsystems/TerminalBallisticsSubsystem.h"`
- `UTerminalBallisticsStatics` : `#include "TerminalBallisticsStatics.h"`
  - Provides some helper functions
- `UBulletDataAsset` : `#include "BulletDataAsset.h"`
- [`FTBProjectileFlightData`](../wiki/API#ftbprojectileflightdata) : `#include "TerminalBallisticsTypes.h`
- [`FTBLaunchParams`](../wiki/API#ftblaunchparams) : `#include "TerminalBallisticsTypes.h"`
##### AddAndFire
Here you have the option of using the static functions provided by `UTerminalBallisticsStatics` instead of directly accessing the subsystem. These functions will attempt to get the subsystem every call however, so keep that in mind.  
The Add/AddAndFire functions will return the Id that was assigned to that bullet/projectile. If you plan on manually launching/removing the bullet/projectile, or want to keep track of it for when delegates are fired to identify the bullet/projectile that caused that event, then you should hold on to this.  
Using UTerminalBallisticsStatics:
- `AddAndFireBullet`/`AddAndFireProjectile`: Does what it says on the tin. Adds a bullet or projectile to the subsystem and immediately fires it.
  - Signatures:
    - `static void AddAndFireBullet(AActor* Owner, TSoftObjectPtr<UBulletDataAsset> Bullet, FTBLaunchParams& LaunchParams, const FTBProjectileId& Id, int32 DebugType = 0)`
    - `static void AddAndFireProjectile(AActor* Owner, const FProjectile& Projectile, const FPhysMatProperties& ProjectilePhysicalProperties, FTBLaunchParams& LaunchParams, const FTBProjectileId& Id, int32 DebugType = 0)`
  - Example usage:
    - `const FTBProjectileId Id = UTerminalBallisticsStatics::AddAndFireBullet(this, Bullet, LaunchParams, Id);`
    - `const FTBProjectileId Id = UTerminalBallisticsStatics::AddAndFireProjectile(this, Projectile, FPhysMatProperties::GetDefault(), LaunchParams, Id);`  

*Note: if you don't have an Id already, you can use `FTBProjectileId::CreateNew()` to generate one, or `FTBProjectileId::None`, which will have the subsystem generate one for you.*

If you choose to reference the subsystem directly:
- `FTBProjectileId AddAndFireBullet(const UBulletDataAsset* BulletDataAsset, const FTBLaunchParams& LaunchParams, const FTBProjectileId& Id, AActor* Owner = nullptr, int32 DebugType = 0)`
- `FTBProjectileId AddAndFireBullet(BulletPointer Bullet, const FTBLaunchParams& LaunchParams, AActor* Owner = nullptr, int32 DebugType = 0, const FTBProjectileId& Id = FTBProjectileId::None)`  
- `FTBProjectileId AddAndFireBullet(FTBBulletSimData& SimData, const FTBLaunchParams& LaunchParams, AActor* Owner = nullptr, int32 DebugType = 0)`
- `FTBProjectileId AddAndFireProjectile(FTBProjectileSimData& ProjectileSimData, const FTBLaunchParams& LaunchParams, const FTBProjectileId& Id, AActor* Owner = nullptr, int32 DebugType = 0)`

You'll notice that when using the subsystem, "Owner" is optional. However, if you do not provide one in the function call then the Owner __must__ be present in the "LaunchParams" struct.

##### Adding, removing, and launching
For this you will need to access the subsystem directly.
###### Adding Bullets:
- `FTBProjectileId AddBullet(FTBBulletSimData& ToAdd, AActor* Owner = nullptr)`
- `FTBProjectileId AddBullet(BulletPointer Bullet, AActor* Owner = nullptr)`
- `FTBProjectileId AddBulletFromDataAsset(const UBulletDataAsset* BulletDataAsset, AActor* Owner, int32 DebugType = 0)`  
This is a helper function to allow you to pass in a bullet via it's data asset.  
Note that "Owner" is __not__ optional in this case.
###### Adding Projectiles:
- `FTBProjectileId AddProjectile(FTBProjectileSimData& ToAdd, const FTBProjectileId& Id, AActor* Owner = nullptr)`
- `TArray<FTBProjectileId> AddProjectiles(TArray<FTBProjectileSimData> ToAdd, TArray<FTBProjectileId>& Ids, AActor* Owner= nullptr)`  
Same as the previous function, but this allows you to add multiple projectiles at once.

###### Removing:
- `void RemoveBullet(FTBBulletSimData& ToRemove)`
- `void RemoveBulletById(const FTBProjectileId& Id)`
- `void RemoveProjectile(FTBProjectileSimData& ToRemove)`
- `void RemoveProjectileById(const FTBProjectileId& Id)`
- `void RemoveProjectiles(TArray<FTBProjectileSimData> ToRemove)`
- `void RemoveProjectilesById(TArray<FTBProjectileId> ToRemove)`

###### Launching/Firing
- `void FireBullet(const FTBProjectileId& Id, const FTBLaunchParams& LaunchParams, int32 DebugType = 0)`
- `void FireProjectile(const FTBProjectileId& Id, const FTBLaunchParams& LaunchParams, int32 DebugType = 0)` 

______
#### Advanced Usage: Callbacks
In addition to the previously mentioned functions and nodes, there are alternative versions which allow you to pass in delegates which are automatically called when certain important events occur.  
Currently, you can provide delegates to listen for the following:
- Completion  
This is fired when a bullet/projectile has terminated simulation, and contains the following information:
  - Id : FTBProjectileId&  
This is the Id of the bullet/projectile that has been terminated.
  - Results : TArray\<FPredictProjectilePathResult\>&  
An array of "FPredictProjectilePathResult" structures, which provide information about each point along the simulation path, the objects hit, etc...
- Impacts  
There are two variations of this event, one is triggered as soon as a bullet/projectile hits something, the other is triggered when the bullet/projectile __exits__ that object.  
Both events will include a struct containing information about the hit, derived from the "FImpact" struct.  
Bullets use the "FImpactParams" struct, while projectiles use the "FImpactParamsBasic" struct.
- Injury  
Triggered when the bullet/projectile hits an object that meets any of the following criteria:
  - The hit component has the "HitZone" gameplay tag.
  - The hit actor is a pawn.
  - The hit component has either the "Flesh" or "Bone" tag. (These are not gameplay tags, just normal tags)
  - The surface type of the hit component is either flesh or bone.  
  
This is similar to the impact event, and also returns the same impact struct, but also includes information about the injury in the form of an "FProjectileInjuryParams" struct. You can find more information on the contents of the "FProjectileInjuryParams" struct [here](../wiki/API#fprojectileinjuryparams).  

By implementing the `ITerminalBallisticsGameModeBaseInterface` interface in your game mode, some of these events will automatically be triggered when a projectile/bullet is fired on the server. The **OnImpact**, **OnExit**, and **OnInjure** events for both projectiles and bullets are available.  
![Game Mode Events](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/1a076a89-ea9f-4c41-a1e7-1b8880f824d4)  

In addition to the above, you can also use the "WithUpdate" function variations to add a delegate that will be called every time the bullet/projectile has updated it's position. Keep in mind that this can be called multiple times per tick and may have performance drawbacks if used improperly.  
The update event contains an "FTBProjectileFlightData" struct which contains the current position of the bullet/projectile along with it's velocity and acceleration in meters per second.

![AddAndFire Callback Nodes](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/59b004ef-5242-448b-a157-4cd48dd28a92)  

##### Adding Callbacks
Once you have placed one of the above blueprint nodes, simple drag off of one of the delegate pins and select "Custom Event".  
![Select Custom Event](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/134e8a45-b41e-4401-80fb-3d245a8cb6b0)
![image](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/439c4572-4987-4203-bd3e-7968f5c29629)  

  
If you are using C++, you can pass in delegates like in the blueprint version, but you also have the option to pass a TFunction which will be called as well.
Some examples:
```cpp
// Using a lambda function:
auto OnUpdate = [](const FTBProjectileFlightData& CurrentFlightData)
{
    // Do something
};
Subsystem->AddAndFireBulletWithUpdate(Bullet, LaunchParams, OnUpdate);

// Using a member function:
UMyClass* MyClass = InstanceOfMyClass; // Some pointer to a class/struct with the member function you want  
auto MemberFunctionPtr = TFunction<void(const FTBProjectileFlightData&)>::CreateUObject(MyClass, UMyClass::OnUpdate);
Subsystem->AddAndFireBulletWithUpdate(Bullet, LaunchParams, MemberFunctionPtr);

// Using a regular function
void OnUpdateFunction(const FTBProjectileFlightData& CurrentFlightData)
{
    // Do something
}
Subsystem->AddAndFireBulletWithUpdate(Bullet, LaunchParams, &OnUpdateFunction);
```


### Tags
Using actor or component level tags, you can direct TerminalBallistics to selectively ignore actors/components entirely, or simply let bullets penetrate without losing any velocity.  
| Tag Name | Description | 
|----------|-------------|
| `TBIgnore` | Object is completely ignored. No hit events are registered. |  
| `TBIgnorePenetration` | Object receives hit events, but no velocity is lost during penetration. |  
| `Impenetrable` | Object receives hit events, but bullets/projectiles cannot penetrate. |  

### Material Setup
To determine what to do when a bullet hits an object, it needs some way to figure out the material properties of that object.  
#### Physical Materials
Primarily, this done through the assignment of a PhysicalMaterial to the object, which can be assigned to the materials it is using. It can also be manually overridden per object through the "Physical Material Override" property for the component.
However, keep in mind that gameplay tags take precedence over physical materials.
#### Gameplay Tags
Alternatively, if your object implements the "IGameplayTagAssetInterface", you can assign it's material using a gameplay tag.  
Material gameplay tags should have a parent of "PhysMat" (ex: "PhysMat.Concrete").
#### Configuration
Of course, all of this is configurable through the plugin configuration.  
To add, remove, or modify materials, you can refer to the "Materials" array in the plugin configuration. This contains all of the material properties, their gameplay tags, and optionally the physical material asset that can be associated with them.  

![Materials Settings](https://github.com/ErikHedberg/Terminal-Ballistics-Example-Project/assets/13501941/6cbcaef1-a559-4733-a039-0ad0559b0a69)  
These materials are added to the `UTBPhysMatManager` singleton class, which is responsible for coordinating the link between materials, surfaces, tags, and physical materials.  
In addition, you can also select data tables containing more material mappings which will be loaded into the PhysMatManager alongside those in the configuration array. This can be done through the "Additional Data Tables To Load" setting.
