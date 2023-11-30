About

# Build All - POP!
Executes all operators under 'Build in Parts' at once.  
Builds a camera, floor, light, sunlight and backlight. Creates a new World shader. Enables and optimizes different EEVEE settings.  
Replaces existing floor, sun light, backlight and active world, if available. Deletes Blender's default cube, camera and light.

_Pro tip: place the operator under Quick Favorites (Q) for even faster results._

***
# Build in Parts

Create the different scene elements separately for more control. Camera + Floor are helpful for animation. The rest are optimizations for lighting and rendering.

## `Camera`
Adds an optimized camera to the scene and deletes the default camera. Multiple cameras can be added at any time.  

Optimizes the following:

* Location and Rotation
* Naming 'CAM.01', 'CAM.02', etc
* Show Name in Viewport
* Focal Length
* Focus Distance
* Clip Start and Clip End
* Passepartout Alpha

### Collection 'Cameras'
Newly built cameras are automatically placed in the Outliner Collection 'Cameras', which will be created if it doesn't exist yet.

## `Floor`
Adds a floor without shadow 'Fuzzy floor' to the scene. Deletes the default cube and replaces any existing Fuzzy floor.

_NOTE: Fuzzy Floor is currently optimized for EEVEE._

### Collection 'Set'
Newly built Fuzzy floor and empty object 'floor_normals' are automatically placed in the Outliner Collection 'Set', which will be created if it doesn't exist yet.

## `Sky`
Adds a world shader 'Fuzzy World' to the scene and replaces any existing world shader.

## `Sun`
Adds an optimized sunlight to the scene and deletes the default light. Replaces any existing 'Sun'.

### Collection 'Set'
Newly built Sun is automatically placed in the Outliner Collection 'Set', which will be created if it doesn't exist yet.

## `Backlight`
Adds an optimized sunlight to function as a backlight to the scene. Replaces any existing 'Backlight'.

### Collection 'Set'
Newly built Backlight is automatically placed in the Outliner Collection 'Set', which will be created if it doesn't exist yet.

## `Optimize EEVEE`
Enables and optimizes different settings.

Enables and optimizes the following:

* Render Engine EEVEE
* Render and Viewport Sampling
* Ambient Occlusion
  * Distance
* Bloom
  * Threshold
  * Radius
* Shadows 
  * Cube Size
  * Cascade Size
  * Soft Shadows
* Depth of Field Jitter Camera
* Render Hair Type
* Color Management 'Filmic'
  * Exposure
  * Gamma
