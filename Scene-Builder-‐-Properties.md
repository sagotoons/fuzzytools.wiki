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

![Floor Shadow](https://github.com/sagotoons/fuzzytools/blob/45f0cf757dafa66c3896d5f83b57bf4bc6d46ba2/images/SceneBuilder_FloorShadow.png)

* **Clamp Min** - Brightens the darkest part of the floor shadow.
* **Dodge** - Brightens the brightest part of the floor.

<img src="https://github.com/sagotoons/fuzzytools/blob/641368a88b248b5bddd49cab3ee0032d280de722/images/floor_clampDodge.png" width="450">