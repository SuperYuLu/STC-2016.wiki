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

### Names
***
*Our geometry will mainly based on a ratio system, we setup the radius of the coil, then the center to center space, overlapping space, etc. , will all be a ratio times this coil radius. Specificly*:
+ ####Geometry:

  - **geoR**: *double* radius of coil pair, assume the same radius for all coils at this moment. e.g. geoR = 5E-2 [m] 
  - **geoDist**: *double* Anti-Helmholtz coil pair center to center distance, e.g. geoDist = geoAspectRatio * geoR
  - **geoAspectRatio**: *double* ratio of centertocenterDist/geoR, e.g. geoRatio = 2 
  - **geoWindings**: *integer* the windings of coil, at first stage we just assume all traps have the same windings.
  - **geoOverlapRatio**: *double* overlapping distance between neighboring coil pairs, this is counting from the end of the previous coil, go backward with distance geoLap, e.g.  |  /  |   / , (\, | each stands for a trap coils),in this case, geoOverlapRatio = 0.5 

+ ####Properties:
  - **totTraps**: *integer* the total number of trap to be simulated
  - **tPeriod**: *double* the period of a single current pulse, e.g. 50us (50us = 50 x 10 ^-6 s) 
  - **zStep**: *double* the spatial step used to calculate magnetic field at different position, it's spatial resolution of simulation) , better to set as a ratio to geoR.
  - **tStep**: *double* the time step used to calculate magnetic field at different time, it's time resolution of simulation) , better to set as a ratio to tPeriod.
  - **maxI**: *double* the peak current value in amperes. 

+ ####Classes
  - **traps**: *class*  where we have geometry info and field info for traps

+ ####Functions
  - **double calField(z, geoR, geoAspectRatio)** : z(*double*) is the relative position relative to the back coil to calculate magnetic fields. return(*double* B)
  - **double findFieldMin(field)** : return(*double* minPos, *double* minB) 
  - **double findFieldMax(field)** : return(*double* maxPos, *double* maxB) 