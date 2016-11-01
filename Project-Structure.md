# Project Structure

### Elements
***
+ Anti-Helmholtz Coil Geometry
  - Windings
  - Radius
  - Center to center distance 
  - Coil overlapping distance 
+ Magnetic field (abs) in between coils
  - Field shape
  - Field minimum
  - Field maximum  
+ Time sequence of current in each coil pair 
  - Current peak value
  - Current pulse length
  - Current on-time overlap
  - Current pulse shape (sin, triangle, etc.)
+ Functions
  - Current pulse shape ( 1/2 period) 
  - Field builder : calculate magnetic field based on given geometry
  - Field max/min finder : find max/min field position/field based on given field
  - Speed/position tracing: trace the moving speed of magnetic field minimum/maximum during a given time period
  - Oscillation frequency calculator: calculate the min/max point oscillation frequency based on speed/position 
+Visualization
  - Generate plots/gifs by using Python/MATLAB 

### Naming tree
***
+ Geometry
  - coilR: radius of coil pair, assume the same radius for all coils at this moment. e.g. coilR = 5E-2 [m] 
  - centerDist: Anti-Helmholtz coil pair center to center distance, e.g. centerDist = geoRatio * coilR
  - geoRatio: ratio of centerDist/coilR, e.g. georatio = 2 
   