# Build All - POP!
Executes all operators under 'Build in Parts' at once.  

_Pro tip: place the operator under Quick Favorites (Q) for even faster results._

# Build in Parts

Create the different scene elements separately for more control. Camera and Floor are helpful for animation. The rest are helpful for lighting and rendering.

## `Camera`
Adds an optimized camera to the scene and deletes the default camera. Multiple cameras can be added at any time.  

Has the following optimizations:
* Location and Rotation
* Naming 'CAM.001', 'CAM.002', etc
* Show Name in Viewport
* Focal Length
* Focus Distance
* Clip Start and Clip End
* Passepartout Alpha

### Collection 'Cameras'
Newly built cameras are automatically placed in the Outliner Collection 'Cameras', which will be created if it doesn't exist yet.

## `Floor`
Adds a plane 'Fuzzy floor' to the scene. Deletes the default cube and replaces any existing 'Fuzzy floor'.

Has the following optimizations:
* Shadow Only shader (EEVEE)
* Shadow Catcher with minimal Ray Visibility (Cycles)
* Disable Selection
* Normal Edit modifier - 'Normal Direction'
* Viewport Display:
  * HIDE Relationship Lines
  * Backface Culling ON

### Normal Direction
Fuzzy floor has a Normal Edit modifier to adjust the normal direction of the floor object. As a target, an empty 'floor_normal' (disabled from viewport) is placed in the scene.

### Collection 'Set'
Newly built Fuzzy floor and floor_normal are automatically placed in the Outliner Collection 'Set', which will be created if it doesn't exist yet.

## `Sky`
Adds a world shader 'Fuzzy World' to the scene and replaces any existing world shader.

## `Sun`
Adds an optimized sunlight to the scene and deletes the default light. Replaces any existing 'Sun'.

Has the following optimizations:
* Location and Rotation
* Light Strength
* Light Angle
* Contact Shadows ON

### Collection 'Set'
Newly built Sun is automatically placed in the Outliner Collection 'Set', which will be created if it doesn't exist yet.

## `Backlight`
Adds an optimized sunlight to function as a backlight to the scene. Replaces any existing 'Backlight'.

Has the following optimizations:
* Location and Rotation
* Light Strength
* Light Specular to zero
* Light Angle
* Contact Shadows ON

### Collection 'Set'
Newly built Backlight is automatically placed in the Outliner Collection 'Set', which will be created if it doesn't exist yet.

## `Optimize EEVEE`
Changes different settings in the Render Properties.

Optimizes the following:

* Render Engine EEVEE
* Ambient Occlusion ON
  * Distance
* Bloom ON
  * Threshold
  * Radius
* Depth of Field:
  * Jitter Camera ON
* Screen Space Reflections:
  * Refraction ON
  * Half Res Trace OFF
  * Trace Precision
* Shadows:
  * Cube Size
  * Cascade Size
  * Soft Shadows ON
* Curves Shape Type 'Strip'
* Color Management 'Filmic'
  * Exposure
  * Gamma
