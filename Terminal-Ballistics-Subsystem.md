### Terminal Ballistics Subsystem
The Terminal Ballistics Subsystem is a Tickable World Subsystem which shares the lifetime of the game world and exists on the server, client, or both depending on the value of the SimulationNetMode setting in the Terminal Ballistics configuration. For more information regarding networking and replication, visit [Networking](../wiki/Networking)  
This subsystem is the hub through which you can add, remove, and fire both projectiles and bullets. Nearly all functions within are thread-safe, unless otherwise specified.  
The basic overview of the subsystem is this:
- Projectiles and bullets can be added, where they will be assigned Ids
- When directed, the subsystem will launch a projectile/bullet with the provided Id using the given launch parameters
- If a projectile/bullet has finished simulating or the user wishes for it to be removed, it will be removed from the subsystem and be deleted.

There are two distinct types of simulated projectiles:
- Projectile
  - Described by the "FTBProjectile" struct, this represents a simple projectile in the shape of a capsule.
- Bullet
  - The main focus of the plugin, these represent bullets and include properties relating to their ballistic performance such as their sectional density and ballistic coefficient.  
Currently, only G1 and G7 ballistic coefficients are supported.  
Bullets are stored as data assets of the type "UBulletDataAsset" in the content browser.
  - Internal bullet representations:
    - FTBBullet: The actual bullet struct.
    - BulletPointer: Globally scoped type alias `typedef TSharedPtr<FTBBullet> BulletPointer;`
    - BulletPointerUnique: Globally scoped type alias `typedef TUniquePtr<FBTBullet> BulletPointerUnique;`  

# API
This is not an exhaustive list, and only covers *public* member functions.  
<details>
<summary>Getters</summary>

##### Note: "Inactive" refers to a bullet or projectile that has not been launched yet or is waiting to be launched.
___
```c++
int GetNumActiveBullets() const;
```
```c++
int GetNumActiveProjectiles() const;
```
###### Returns the number of bullets or projectiles currently simulating, respectively.  
___
  
```c++
bool HasActiveBullets() const;
```
```c++
bool HasActiveProjectiles() const;
```
###### Returns whether or not any bullets or projectiles are currently simulating, respectively.  
___
```c++
int GetNumInactiveBullets() const;
```
```c++
int GetNumInactiveProjectiles() const;
```
###### Returns the number of bullets or projectiles not currently simulating, respectively.  
___
```c++
int GetTotalBullets() const;
```
```c++
int GetTotalProjectiles() const;
```
###### Returns the number of bullet or projectiles present in the subsystem, respectively.
___
 ```c++
bool HasInactiveBullets() const;
```
```c++
bool HasInativeProjectiles() const;
```
###### Returns whether or not any bullets or projectiles are currently inactive, respectively.  
___
```c++
bool HasAnyBullets() const;
```
```c++
bool HasAnyProjectiles() const;
```
###### Returns whether or not any bullets or projectiles are present in the subsystem, respectively.  
___
```c++
bool HasAnyBulletsOrProjectiles() const;
```
###### Checks to see if there are any bullets/projectiles on the Projectile Thread.
___
```c++
bool HasBullet(const FTBProjectileId Id) const;
```
###### Checks to see if there is a bullet with the given Id.
```c++
bool HasProjectile(const FTBProjectileId& Id) const;
```
###### Checks to see if there is a projectile with the given Id.
___
##### C++ Only
```c++
bool HasBullet(const FTBBulletSimData& Bullet) const;
```
```c++
bool HasProjectile(const FTBProjectileSimData& Projectile) const;
```
___
```c++
bool HasBulletInInactive(const FTBBulletSimData& Bullet) const;
```
###### Checks to see if there is a bullet with the given Id currently inactive
```c++
bool HasProjectileInInactive(const FTBProjectileSimData& Projectile) const;
```
###### Checks to see if there is a projectile with the given Id currently inactive.
___
##### C++ Only
```c++
bool GetBullet(const FTBProjectileId& Id, FTBBulletSimData& Bullet) const;
```
```c++
bool GetProjectile(const FTBProjectileId& Id, FTBProjectileSimData& Projectile) const
```
</details>

<ins>More to come</ins>