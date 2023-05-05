# Projectile Motion
See <https://en.wikipedia.org/wiki/Projectile_motion> for the basics of projectile motion.
Since this plugin aims to simulate the ballistics of high velocity projectiles, a Reynolds number above 1000 is assumed and as such Newton drag is used as opposed to the low-velocity case where Stoke's drag would be applicable.
Newton drag is proportional to the square of the projectile's speed: $F_{air} = -kv^2$, and the one-dimensional drag force $F_D$ can be expressed as follows:  
```math
F_D(s) = \frac{1}{2} C_D A 𝜌 s^{2}
```
