About

# Build All - POP!
Executes all operators under 'Build in Parts' at once.  
Builds a camera, floor, light, sunlight and backlight. Creates a new World shader. Enables and optimizes different EEVEE settings.  
Replaces existing floor, sun light, backlight and active world, if available. Deletes Blender's default cube, camera and light.
***
# Build in Parts
## CAMERA
Adds an optimized camera to the scene and replaces the default camera. Multiple cameras can be added at any time.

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

![image](https://github.com/sagotoons/fuzzytools/assets/151992752/116caba8-cc7e-419d-9179-f34b4672918c)

## FLOOR
Adds a floor without shadow ('Fuzzy floor') to the scene.

_NOTE: Fuzzy Floor is currently optimized for EEVEE._


## SKY
Adds a world shader 'Fuzzy World' to the scene.

## SUN
Adds an optimized sun light to the scene.

## BACKLIGHT
Adds an optimized backlight to the scene.

## OPTIMIZE EEVEE
Enables and optimizes different settings.

Enables and optimizes the following:

* Render Engine EEVEE
* Render and Viewport Sampling
* Ambient Occlusion
  * Distance
* Bloom
  * Threshold
  * Radius
* Shadows Cube and Cascade Size
* Soft Shadows
* Depth of Field Jitter Camera
* Render Hair Type
* Color Management 'Filmic'
* Exposure and Gamma
