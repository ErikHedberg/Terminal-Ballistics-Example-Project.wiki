![Icon248](https://user-images.githubusercontent.com/13501941/235820748-6e8cdca1-39d9-4826-bf88-950c143bd0bd.png)
# Overview

TerminalBallistics is a code-plugin for Unreal Engine that implements ballistic simulation in a user-friendly, configurable manner.

The aim of this plugin is to allow anyone to integrate complex and realistic ballistics into their project, regardless of skill level. From simple to use blueprint nodes to in depth functions, there's something for everyone, beginner or expert.  
Choose from a set of built-in calibrated bullets or create your own using a simple to use data asset driven system with plenty of options to choose from.



## Quick-Start
### Basic Requirements
- Unreal Engine (5.0+)
- A project using an engine version compatible with this plugin (5.0+)
  - If you do not already have one or wish to start fresh, you can download the example project for your preferred engine version from *__RELEASES LINK__*
- The Terminal Ballistics plugin

### Installation
Once you have your project, open it in the Unreal Engine Editor.
1. Open the "Plugins" menu and enable the "Terminal Ballistics" plugin.
2. Restart the editor.
3. Navigate to the "Terminal Ballistics" section in the "Project Settings" menu.
   - Ensure settings are configured to your preferences. Primarily focus on "Surface Types" and "Projectile Trace Channel". See *__CONFIG LINK__* for more information.

______
### Terminal Ballistics Subsystem
The Terminal Ballistics Subsystem is a tickable World Subsystem which shares the lifetime of the game world and exists only on the server.
It is the hub through which you can add, remove, and fire both projectiles and bullets. Nearly all functions within are thread-safe.  
The basic overview of the subsystem is this:
- Projectiles and bullets can be added, where they will be assigned Ids
- When directed, the subsystem will launch a projectile/bullet with the provided Id using the given launch parameters
- If a projectile/bullet has finished simulating or the user wishes for it to be removed, it will be removed from the subsystem.
______
### Adding and Firing Projectiles
There are two distinct types of simulated projectiles:
- Projectile
  - Described by the "FProjectile" struct, this represents a simple projectile in the shape of a capsule.
- Bullet
  - The main focus of the plugin, these are intended to represent bullets and include properties relating to their ballistic performance such as their sectional density and ballistic coefficient
    - Currently, only G1 and G7 ballistic coefficients are supported
Though represented internally as "Bullet", "FBullet", or "BulletPointer", user defined bullets are stored as data assets of the type "UBulletDataAsset" in the content browser.


#### Method 1: Using the Blueprint Graph
_Most nodes will require an actor to serve as the projectile's "owner", so be sure that you can provide one._  
To add a bullet or projectile, simple use the "Add Bullet" or "Add Projectile" nodes respectively.
When adding a bullet/projectile, you will be given it's Id. This is effectively a reference to the bullet/projectile within the subsystem, so you shouldn't discard it.

To remove a bullet/projectile from the subsystem, simply pass in the appropriate Id you obtained earlier into the "Remove Bullet" or "Remove Projectile" nodes.

Launching is almost identical, but you will also need to provide additional information about where to launch from, the launch velocity, etc...

If you would like to immediately launch a bullet/projectile instead of adding it and then launching it at some later point in time, you can make use of the "Add And Fire Bullet" or "Add And Fire Projectile" nodes.  
![AddAndFireBullet](https://user-images.githubusercontent.com/13501941/235821001-386dd127-4677-4e5d-80fb-7101ca0e997a.png)

##### Adding in bulk
Adding and launching multiple projectiles at once can be achieved using the "Add Projectiles" node and the "Add And Fire Projectiles node. This works exactly the same as the previous examples, however these functions take in __arrays__ of information as parameters.  
Currently bullets are not supported for bulk operations.  
Note: You may notice multiple versions of these nodes, one is a member of the subsystem, while the other is a static function. Both do the same thing.  
