# Projectile Motion
*Note: This only applies to a 3DOF flight model.*

See <https://en.wikipedia.org/wiki/Projectile_motion> for the basics of projectile motion.

Simplistically, the system of equations governing our projectile movement are:  
```math
\begin{gather*}
\frac{\Delta x}{\Delta t} & = & v(t) & \\\
\frac{\Delta v}{\Delta t} & = & \dot{v}( t) \  & = & \begin{bmatrix}
0\\
-9.81\\
0
\end{bmatrix} -\ \frac{\hat{F}_{D}( v)}{m}\\
\end{gather*}
```

```math
\text{Equivalently: }\;\\
\begin{gather*}
\dot{x}(t)&\;=\;& v(t)\\
\ddot{x}(t)&\;=\;& \dot{v}(t)
\end{gather*}
```
  
```math
\begin{array}{ c l }
\text{Where:}\
\text{m} & \text{is the mass of the projectile}&\\ 
\hat{F}_{D}( v)&\text{ is the drag force}&
\end{array}
```
## Drag
Since this plugin aims to simulate the ballistics of high velocity projectiles, Reynolds numbers $\geq1000$ are assumed and as such Newton drag is used as opposed to the low-velocity case where Stoke's drag would be applicable.  
We can define the one-dimensional drag force $F_D$ and the drag vector $\hat{F}_D$ as  
```math
\begin{gather}
F_{D}( s) \ =\ \frac{1}{2} C_{D} \;A\; \rho \;s^{2} \notag\\
\rho =1.225 \notag\\
\\
\hat{F_D}(\hat{v}) \ =\ \begin{bmatrix}
F_{D}( v_{x})\\
F_{D}( v_{y})\\
F_{D}( v_{z})
\end{bmatrix}\\
\begin{array}{ c l }
\text{Where:} & \\
\hat{C_D} & \text{is the coefficient of drag on each axis}\\
\hat{A} & \text{is the cross sectional area on each axis}\\
\rho  & \text{is the fluid density}\\
s & \text{is the speed relative to the fluid}
\end{array} \notag\\
\notag\\
\text{Consequently, the acceleration due to drag can be defined as:}\\
\hat{A}_{D}(\hat{v}) \ =\ \frac{\hat{F}_{D}(\hat{v})}{m}
\end{gather}
```
Air density and the coefficient of drag are shown to be constant here for simplicity.
- Using an appropriate [drag complexity](/API#etbdragcomplexity) setting, an accurate air density can be calculated based on the position of the projectile and the world environment.  
- The coefficient of drag is calculated based on the projectile velocity and shape.
## Integration
#### Semi-implicit Euler
```math
\begin{gather}
\begin{array}{ l c l }
v_{n+1} & = & v_{n} +\ g( t_{n} ,x_{n}) \ \Delta t\\
 &  & \\
x_{n+1} & = & x_{n} +\ f( t_{n} ,x_{n+1}) \ \Delta t\\
 & = & x_{n} +v_{n+1} \Delta t\\
 & = & x_{n} +v_{n} +g( t_{n} ,x_{n}) \Delta t^{2}
\end{array}\\
\\
\text{With}\\
f(t, v) = v(t)\\
g(t, v) = \dot{v}(t)\\
\end{gather}
```
#### Velocity-Verlet
```math
\begin{gather}
&x_{n+1} \;=\;x_{n} + v( t_{n}) \ \Delta t\ +\ \frac{1}{2} \ \dot{v}( t_{n}) \ \Delta t^{2}&\\
&v_{n+1} \;=\;v_{n} +\frac{1}{2} \ [\dot{v}( t) +\dot{v}( t+\Delta t)] \ \Delta t&
\end{gather}
```

Though both are implemented, Velocity-Verlet is currently used over the Semi-Implicit Euler method due to it's higher accuracy, lower error, and lower drift for a similar computational price.