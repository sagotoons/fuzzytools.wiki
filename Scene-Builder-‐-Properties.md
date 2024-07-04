Inside these panels it's possible to adjust some properties of Fuzzy World (world shader) and Fuzzy floor.

# Background
Appears once world shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Controls the background color. Does not affect the lighting on objects in the scene.

![Background](https://github.com/sagotoons/fuzzytools/blob/7eb45fa3502dfe17a7d8a9842b0083b7951fe8fe/images/SceneBuilder_Background_v2.png)

* **Palette** - Collection of 2 colors for backup or reference.
* **Sky Colors** - Set the primary and secondary color for the background. With option to swap the colors.
* **Gradient** - Enable/disable gradient background. Default ON.
* **Radial/Linear** - Set gradient background to Radial or Linear. Default Radial.
* ![](https://github.com/sagotoons/fuzzytools/blob/4b1177c13c6167cfa30af7f1842739bf3debd5bd/images/ICON_EARTH.png) **World Icon** - Use global world coordinates for Linear Gradient. Default OFF. 
* **Scale from Horizon** - Scale gradient from horizon. Makes the gradient shorter or longer.

# HDRI
Appears once world shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Affects the lighting on 3d objects.

![HDRI](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/SceneBuilder_HDRI.png)

* **Rotation** - Rotation of the HDRI environment texture.
* **Strength** - Strength of the HDRI World shader.

# Floor Shadow 
Appears once object 'Fuzzy floor' is created with 'Floor' in Scene Builder. Allows for adjusting the shadows (i.e. the transparency) on the floor. EEVEE only.

![Floor Shadow](https://github.com/sagotoons/fuzzytools/blob/4c1fdb1b92b6d08bba4ed4758c1d91ab2212e3d5/images/SceneBuilder_FloorShadow_v2.png)

* **Clamp Dark** - Brightens the darkest parts of the floor.
* **Dodge Bright** - Brightens the brightest parts of the floor.

<img src="https://github.com/sagotoons/fuzzytools/blob/0bcbc32456c2020d877f30e34c808545b7da865b/images/floor_clampDodge.png" width="450">

* **Value Fix** - Tweaks the final values of the floor.
* **Floor Holdout** - Sets the non-shadow parts of the floor to transparent.
* **Film Transparent** - From Render Properties. Makes world background transparent.

<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_disabled.png" width="320">
<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_enabled.png" width="320">

_Both Floor Holdout and Film Transparent appear once world shader 'Fuzzy World' is created._