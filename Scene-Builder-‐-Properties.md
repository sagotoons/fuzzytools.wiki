Some properties of the background (sky), world lighting and floor can be changed and animated in the panels listed below, which makes it unnecessary to go into the shader nodes.

# Sky
Appears once World shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Controls the sky or background color. Does not affect the lighting on 3d objects.

![Sky](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/SceneBuilder_Sky.png)

* **Colors** - Set the primary and secondary color for the background, with option to switch the colors.
* **Gradient** - Enable/disable gradient background. Default ON.
* **Radial/Linear** - Set gradient background to Radial or Linear. Default Radial.
* **WORLD ICON** - Use global world coordinates for Linear Gradient. Default OFF.
* **Scale from Horizon** - Scale gradient from horizon.

# HDRI
Appears once World shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Affects the lighting on 3d objects.

![HDRI](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/SceneBuilder_HDRI.png)

* **Rotation** - Rotation of the HDRI environment texture.
* **Strength** - Strength of the HDRI World shader.

# Floor Shadow 
Appears once object 'Fuzzy floor' is created with 'Floor' in Scene Builder. Allows for adjusting the shadows (i.e. the transparency) on the floor. EEVEE only.

![Floor Shadow](https://github.com/sagotoons/fuzzytools/blob/50e1b4fc9784d0842adf5e54d262602752c5ab28/images/SceneBuilder_FloorShadow.png)

* **Clamp Min** - Brightens the darkest part of the floor shadow.
* **Dodge** - Brightens the brightest part of the floor.

<img src="https://github.com/sagotoons/fuzzytools/blob/641368a88b248b5bddd49cab3ee0032d280de722/images/floor_clampDodge.png" width="450">

* **Brightness** - Tweaks the value of the floor shadows.
* **Floor Holdout** - Sets the non-shadow parts of the floor to transparent. Useful when Properties > Render > Transparent is enabled.
The option appears once World shader 'Fuzzy World' is created.

<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_disabled.png" width="320">
<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_enabled.png" width="320">


## Animating Scene Builder Properties
All custom properties in Scene Builder can be animated, but the shader properties controlled by these custom properties don't update automatically in the viewport during a frame change. When any Scene Builder property is keyframed, an option (button) 'Scene Animation' appears in the Scene Builder panel header to still update the properties. Due to a slight drop in frame rate, this option is disabled by default.
 
![](https://github.com/sagotoons/fuzzytools/blob/46b72fda093daffedfc808f7763f19d9fa7f07c6/images/sceneBuilder_animate.png)

This option is enabled automatically during rendering.