# Projectile Motion
See <https://en.wikipedia.org/wiki/Projectile_motion> for the basics of projectile motion.

Simplistically, the system of equations governing our projectile movement are:  
```math
\begin{gather*}
\begin{array}{ c c l c c c c }
 \begin{array}{l}
\frac{\Delta x}{\Delta t} \ \ \\
\ 
\end{array} & = & v( t) &  &  & \ = & f( t,v)\\
\frac{\Delta v}{\Delta t} & = & \dot{v}( t) \  & = & \begin{bmatrix}
0\\
-9.81\\
0
\end{bmatrix} -\ \frac{\hat{F}_{D}( v)}{m} & \ = & g( t,v)
\end{array}\\
\\
\begin{array}{ c c c }
\dot{x} & = & f( t,v)\\
\ddot{x} & = & g( t,\ v)
\end{array}\\
\end{gather*}
```
## Drag
Since this plugin aims to simulate the ballistics of high velocity projectiles, a Reynolds number above 1000 is assumed and as such Newton drag is used as opposed to the low-velocity case where Stoke's drag would be applicable.  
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
\end{array} \notag
\end{gather}
```