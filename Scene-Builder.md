About

# Build All - POP!
Executes all operators under Build in Parts at once.  
Builds a camera, floor, light, sunlight and backlight. Creates a new World shader. Enables and optimizes different EEVEE settings.  
Replaces existing floor, sun light, backlight and active world, if available. Deletes Blender's default cube, camera and light.
***
# Build in Parts
## Camera
Adds an optimized camera to the scene and replaces the default camera.

Optimizes the following:
* Name 'CAM.01', 'CAM.02', etc
* Show name in Viewport
* Focal Length
* Clip Start and Clip End
* Passepartout Alpha

### Collection 'Cameras'
Created cameras will automatically be placed in the Collection 'Cameras' in the Outliner.

![image](https://github.com/sagotoons/fuzzytools/assets/151992752/116caba8-cc7e-419d-9179-f34b4672918c)

_The collection 'Cameras' will be created if it doesn't exist yet._

## Floor
Adds a floor without shadow ('Fuzzy floor') to the scene.


## Sky
Adds a world shader 'Fuzzy World' to the scene.

## Sun
Adds an optimized sun light to the scene.

## Backlight
Adds an optimized backlight to the scene.

## Optimize EEVEE
Enables and optimizes different settings.