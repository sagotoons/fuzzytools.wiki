Camera Control gives quick access to different properties and operators regarding cameras and everything related.

# Scene
![Scene](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/CameraControl_Scene.png)

**Scene Properties:**  
Active Camera Browser, Lock Camera to View, Motion Blur, and Motion Blur Shutter.

## Scene Operators
![Scene Properties](https://github.com/sagotoons/fuzzytools/blob/46d51e7c7205faa9f8f2a9674de8313e0daec41e/images/CameraControl_Scene_operators.png)

### 1. `Select the Active Camera`
### 2. `Align Camera to View`
### 3. `Build Camera` \*
Same operator from Scene Builder. Adds an optimized camera to the scene and deletes the default camera.

### 4. `Motion Blur On/Off` \*
Add a marker to enable or disable motion blur at current frame. Shutter time can also be controlled with an 'mblur_on' marker.  
Valid motion blur naming are 'mblur_on', 'mblur_off', 'mblur_on 0.5', 'mblur_on0.5', and 'mblur_on_0.5'.

Once a motion blur marker is added to the timeline, the option (button) 'Scene Animate' appears in the Camera Control panel header. Enabling it will update Motion Blur and Shutter during a frame change.

![](https://github.com/sagotoons/fuzzytools/blob/d6d4dc248561cbdbdcea73f95173f999a488a9a5/images/cameraControl_animate.png)

Since this option is enabled automatically during rendering, it could potentially be ignored.

### 5. `Copy Shutter to Markers` \*
Copy current shutter time to selected 'mblur_on' markers. 

# Selected Camera
![Selected Camera](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/CameraControl_SelectedCamera.png)

**Selected Camera Properties:**  
Focal Length, Show Name and Limits, Clip Start and End, Passepartout, DoF, Focus Object, Focus Distance, and F-Stop.

## Selected Camera Operators
![Selected Camera Operators](https://github.com/sagotoons/fuzzytools/blob/46d51e7c7205faa9f8f2a9674de8313e0daec41e/images/CameraControl_SelectedCamera_operators.png)

### 1. `Make Selected Camera Active`

### 2. `Bind Camera to Marker`
Bind the selected camera to a marker on the current frame. Requires an animation editor to be open.

### 3. `Rename as Variant` \*
Rename selected cameras as alphabetic variants of active camera. Requires at least 2 cameras to be selected.  

<img src="https://github.com/sagotoons/fuzzytools/blob/d6d4dc248561cbdbdcea73f95173f999a488a9a5/images/renameVariant_before.png" width="460"> <img src="https://github.com/sagotoons/fuzzytools/blob/d6d4dc248561cbdbdcea73f95173f999a488a9a5/images/renameVariant_after.png" width="460">

_Note: only works with naming convention 'CAM.###'_

### 4. `3D Cursor to Focus Distance` \*
Set distance to 3D Cursor as camera focus distance.

***
_\* Unique Fuzzy Tools Operator_