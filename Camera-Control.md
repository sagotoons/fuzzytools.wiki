Camera Control gives quick access to different properties and operators regarding cameras and everything related.

# Scene
![Scene](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/CameraControl_Scene.png)

**Scene Properties:**  
Active Camera Browser, Lock Camera to View, Motion Blur, and Motion Blur Shutter.

## Scene Operators
![Scene Properties](https://github.com/sagotoons/fuzzytools/blob/46d51e7c7205faa9f8f2a9674de8313e0daec41e/images/CameraControl_Scene_operators.png)

### `1. Select the Active Camera`
### `2. Align Camera to View`
### `3. Build Camera` _Fuzzy Tools operator_
Same operator from Scene Builder. Adds an optimized camera to the scene and deletes the default camera.

### `4. Motion Blur On/Off` _Fuzzy Tools operator_
Add a marker to enable or disable motion blur at current frame.

### `5. Copy Shutter to Markers` _Fuzzy Tools operator_
Copy current shutter time to selected 'mblur_on' markers. 

# Selected Camera
![Selected Camera](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/CameraControl_SelectedCamera.png)

**Selected Camera Properties:**  
Focal Length, Show Name and Limits, Clip Start and End, Passepartout, DoF, Focus Object, Focus Distance, and F-Stop.

## Selected Camera Operators
![Selected Camera Operators](https://github.com/sagotoons/fuzzytools/blob/46d51e7c7205faa9f8f2a9674de8313e0daec41e/images/CameraControl_SelectedCamera_operators.png)

### `1. Make Selected Camera Active`
Set selected camera as the active camera for this scene.

### `2. Bind Camera to Marker`
Bind the selected camera to a marker on the current frame. Requires an animation editor to be open.

### `3. Rename as Variant` _Fuzzy Tools operator_
Rename selected cameras as alphabetic variants of active camera. Requires at least 2 cameras to be selected.  
_Note: only works with naming convention 'CAM.###'_

### `4. 3D Cursor to Focus Distance` _Fuzzy Tools operator_
Set distance to 3D Cursor as camera focus distance.