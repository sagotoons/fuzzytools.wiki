Camera Control gives quick access to different properties and operators regarding cameras and everything related.

# Scene

![Scene Properties](https://github.com/sagotoons/fuzzytools/blob/df9f551ee9aefe9b78fbfaef193787cfb321b750/images/CameraControl_Scene_v2_operators.png)

**Scene Properties:** Active Camera Browser, Lock Camera to View, Motion Blur, and Motion Blur Shutter.

### Scene Operators:

#### 1. `Select the Active Camera`
#### 2. `View Camera`
#### 3. `Align Camera to View`
#### 4. `Build Camera` \*
Same operator from Scene Builder. Adds an optimized camera to the scene and deletes the default camera.

#### 5 & 6. `Motion Blur On/Off` \*
Add a marker to enable or disable motion blur at current frame. Shutter time can also be controlled with an 'mblur_on' marker.  
Valid motion blur marker names: 
- `mblur_off`
- `mblur_on`
- `mblur_on 0.5` /  `mblur_on0.5` /  `mblur_on_0.5`

Once a motion blur marker is added to the timeline, the option (button) 'Scene Animate' appears in the Camera Control panel header. Enabling it will update Motion Blur and Shutter during a frame change.

![](https://github.com/sagotoons/fuzzytools/blob/893d09713620a9ab2bb343070e502e6572fb7f2b/images/cameraControl_animate.png)

_This option is enabled automatically during rendering._

#### 7. `Copy Shutter to Markers` \*
Copy current shutter time to selected 'mblur_on' markers. 

# Selected Camera

![Selected Camera Operators](https://github.com/sagotoons/fuzzytools/blob/df9f551ee9aefe9b78fbfaef193787cfb321b750/images/CameraControl_SelectedCamera_v2_operators.png)

**Selected Camera Properties:** Focal Length, Show Name and Limits, Clip Start and End, Passepartout, DoF, Focus Object, Focus Distance, and F-Stop.

### Selected Camera Operators:

#### 1. `Make Selected Camera Active`

#### 2. `Bind Camera to Marker`
Bind the selected camera to a marker on the current frame. Requires an animation editor to be open.

#### 3. `Rename as Variant` \*
Rename selected cameras as alphabetic variants of active camera. Requires at least 2 cameras to be selected.  

<img src="https://github.com/sagotoons/fuzzytools/blob/d6d4dc248561cbdbdcea73f95173f999a488a9a5/images/renameVariant_before.png" width="460"> <img src="https://github.com/sagotoons/fuzzytools/blob/d6d4dc248561cbdbdcea73f95173f999a488a9a5/images/renameVariant_after.png" width="460">

_Note: only works with naming convention 'CAM.###'_

#### 4. `3D Cursor to Focus Distance` \*
Set distance to 3D Cursor as camera focus distance.

***
_\* Unique Fuzzy Tools Operator_