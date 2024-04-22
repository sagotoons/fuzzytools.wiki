Some properties of the background (sky), world lighting and floor can be changed and animated in the panels listed below, which makes it unnecessary to go into the shader nodes.

# Sky
Appears once World shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Controls the sky or background color. Does not affect the lighting on 3d objects.

![Sky](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/SceneBuilder_Sky.png)

* **Colors** - Set the primary and secondary color for the background, with option to switch the colors.
* **Gradient** - Enable/disable gradient background. Default ON.
* **Radial/Linear** - Set gradient background to Radial or Linear. Default Radial.
* ![](https://github.com/sagotoons/fuzzytools/blob/4b1177c13c6167cfa30af7f1842739bf3debd5bd/images/ICON_EARTH.png) **World Icon** - Use global world coordinates for Linear Gradient. Default OFF. 
* **Scale from Horizon** - Scale gradient from horizon.

### Animating Sky Properties
All Sky properties can be animated, but these custom properties don't update automatically in the viewport during a frame change. When any Sky property is keyframed, an option (button) 'Scene Animation' appears in the Scene Builder header to update the properties in viewport. Due to a slight drop in frame rate, this option is disabled by default.

![](https://github.com/sagotoons/fuzzytools/blob/e5d817cce9a34b1f926998d6797c815f7305bc04/images/sceneBuilder_animate.png)

_This option is enabled automatically during rendering._

# HDRI
Appears once World shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Affects the lighting on 3d objects.

![HDRI](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/SceneBuilder_HDRI.png)

* **Rotation** - Rotation of the HDRI environment texture.
* **Strength** - Strength of the HDRI World shader.

# Floor Shadow 
Appears once object 'Fuzzy floor' is created with 'Floor' in Scene Builder. Allows for adjusting the shadows (i.e. the transparency) on the floor. EEVEE only.

![Floor Shadow](https://github.com/sagotoons/fuzzytools/blob/4c1fdb1b92b6d08bba4ed4758c1d91ab2212e3d5/images/SceneBuilder_FloorShadow_v2.png)

* **Clamp Dark** - Brightens the darkest parts of the floor.
* **Dodge Bright** - Brightens the brightest parts of the floor.

<img src="https://github.com/sagotoons/fuzzytools/blob/0bcbc32456c2020d877f30e34c808545b7da865b/images/floor_clampDodge.png" width="450">

* **Value Fix** - Tweaks the value of the floor shadow.
* **Floor Holdout** - Sets the non-shadow parts of the floor to transparent.
* **Film Transparent** - From Render Properties. Makes world background transparent.

<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_disabled.png" width="320">
<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_enabled.png" width="320">

_Both Floor Holdout and Film Transparent appear once world shader 'Fuzzy World' is created._