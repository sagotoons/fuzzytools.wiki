# Build All - POP!
Executes all operators under 'Build in Parts' at once.

![Build All](https://github.com/sagotoons/fuzzytools/blob/f3716b76bbcdbd0bbb631c68eb08386e1e4bce0d/images/SceneBuilder_BuildAll.png)


_Pro tip: place the operator under Quick Favorites (Q) for even quicker results._

# Build in Parts

Create the different scene elements separately for more control. Camera and Floor are helpful for animation. The rest are helpful for lighting and rendering.

![Build in Parts](https://github.com/sagotoons/fuzzytools/blob/f3716b76bbcdbd0bbb631c68eb08386e1e4bce0d/images/SceneBuilder_BuildInParts.png)

## `Camera`
Adds an optimized camera to the scene and deletes the default camera.

Has the following optimized:
* Location and Rotation
* Naming 'CAM.001', 'CAM.002', etc
* Show Name in Viewport
* Focal Length
* Focus Distance
* Clip Start and Clip End
* Passepartout Alpha

### Collection 'Cameras'
Newly built cameras are automatically placed in the outliner collection 'Cameras' (will be created if it doesn't exist yet).

![Collection Cameras](https://github.com/sagotoons/fuzzytools/blob/85f85acad83d7bb124ced1146dc234449b266528/images/Collection_Cameras.png)


## `Floor`
Adds a plane 'Fuzzy floor' to the scene. Deletes the default cube and replaces any existing 'Fuzzy floor'.

Has the following optimized:
* Shadow Only shader (EEVEE)
* Shadow Catcher and minimal Ray Visibility (Cycles)
* Disabled Selection
* Normal Edit modifier - 'Normal Direction'
* Viewport Display:
  * HIDE Relationship Lines
  * Backface Culling ON

### Normal Edit Modifier 'Normal Direction'
Because EEVEE does not allow the use of light groups, Fuzzy floor has a Normal Edit modifier to adjust the normal direction of the floor object. As a target, empty object 'floor_normal' (disabled from viewport) is placed in the scene.
 
<img src="https://github.com/sagotoons/fuzzytools/blob/f9d28922cf3678c527881301ce0df670cd189110/images/floorNormal_3DView.png" width="425">

With the Normal Edit Modifier, shadows cast in specific directions will not appear on Fuzzy Floor depending on the empty object's position relative to the floor's origin. To manipulate the shadows cast on Fuzzy Floor, adjust the empty object's location.

<img src="https://github.com/sagotoons/fuzzytools/blob/f9d28922cf3678c527881301ce0df670cd189110/images/floorNormal_front.png" width="360">
<img src="https://github.com/sagotoons/fuzzytools/blob/f9d28922cf3678c527881301ce0df670cd189110/images/floorNormal_back.png" width="360">

_Either shadows from Sun or RimLight are visible, depending on location of Empty 'floor_normal'._

### Collection 'Set'
Newly built Fuzzy floor and floor_normal are automatically placed in the outliner collection 'Set' (will be created if it doesn't exist yet).

![Collection Set](https://github.com/sagotoons/fuzzytools/blob/85f85acad83d7bb124ced1146dc234449b266528/images/Collection_Set_Floor.png)

## `Sky`
Adds a world shader 'Fuzzy World' to the scene and replaces any existing world shader.

## `Sun`
Adds an optimized sunlight 'Sun' to the scene and deletes the default light.

Has the following optimized:
* Location and Rotation
* Light Strength
* Light Angle
* Contact Shadows ON

### Collection 'Set'
Newly built Sun is automatically placed in the Outliner Collection 'Set' (will be created if it doesn't exist yet).

![Collection Set](https://github.com/sagotoons/fuzzytools/blob/85f85acad83d7bb124ced1146dc234449b266528/images/Collection_Set_Sun.png)

## `Rim Light`
Adds an optimized sunlight 'RimLight' to function as a rim light to the scene.

Has the following optimized:
* Location and Rotation
* Light Strength
* Light Specular to zero (EEVEE)
* Disable Glossy Ray Visibility (Cycles)
* Light Angle
* Contact Shadows ON (EEVEE)

### Collection 'Set'
Newly built RimLight is automatically placed in the outliner collection 'Set' (will be created if it doesn't exist yet).

![Collection Set](https://github.com/sagotoons/fuzzytools/blob/85f85acad83d7bb124ced1146dc234449b266528/images/Collection_Set_RimLight.png)

## `Optimize EEVEE`
Optimizes the following EEVEE settings in the Render Properties:

* Render Engine EEVEE
* Ambient Occlusion ON
  * Distance
  * Factor
  * Bent Normals OFF
* Bloom ON
  * Threshold
  * Radius
* Depth of Field:
  * Max Size
  * Jitter Camera ON
* Screen Space Reflections:
  * Refraction ON
  * Half Res Trace OFF
  * Trace Precision
* Shadows:
  * Cube Size
  * Cascade Size
  * Soft Shadows ON
* Curves Shape Type Strip
* Color Management:
  * View Transform Filmic
  * Exposure
  * Gamma
