Inside these panels it's possible to adjust some properties of Fuzzy World (world shader) and Fuzzy floor.

# Background
Appears once world shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Controls the background color. Does not affect the lighting on objects in the scene.

![Background](https://github.com/sagotoons/fuzzytools/blob/79ed91ff2613337ca6627ad13a237cfecc0af94d/images/SceneBuilder_Background_v2.png)

* **Palette** - Collection of 2 colors for backup or reference.
* **Sky Colors** - Set the primary and secondary color for the background. With option to swap the colors.
* **Gradient** - Enable/disable gradient background. Default ON.
* **Radial/Linear** - Set gradient background to Radial or Linear. Default Radial.
* ![](https://github.com/sagotoons/fuzzytools/blob/4b1177c13c6167cfa30af7f1842739bf3debd5bd/images/ICON_EARTH.png) **World Icon** - Use global world coordinates for Linear Gradient. Default OFF. 
  * Different additional properties will appear depending on the Gradient settings.
* **Transparent** - From Render Properties 'Film'. Makes world background transparent.

# Fuzzy Floor 
Appears once object 'Fuzzy floor' is created with 'Floor' in Scene Builder. Allows for adjusting the shadows on the floor. EEVEE only.

![Fuzzy Floor](https://github.com/sagotoons/fuzzytools/blob/79ed91ff2613337ca6627ad13a237cfecc0af94d/images/SceneBuilder_HDRI_v2.png)

* **AO Distance** - Increases floor AO distance. _(EEVEE Next)_
* **AO Factor** - Increases floor AO strength. _(EEVEE Next)_
* **AO Method** - floor material Render Method. _(EEVEE Next)_
* **Clamp Dark** - Brightens the darkest parts of the floor.
* **Dodge Bright** - Brightens the brightest parts of the floor.

<img src="https://github.com/sagotoons/fuzzytools/blob/0bcbc32456c2020d877f30e34c808545b7da865b/images/floor_clampDodge.png" width="450">

* **Value Fix** - Tweaks the final values of the floor.
* **Floor Holdout** - Sets the non-shadow parts of the floor to transparent.
* **Normal Edit** - Enable/disable the floor's Normal Edit modifier in viewport and render.

<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_disabled.png" width="320">
<img src="https://github.com/sagotoons/fuzzytools/blob/affa93bc1957c1f1a1496f132c9cb43a07c44e6c/images/FloorHoldout_enabled.png" width="320">

_Floor Holdout will appear once world shader 'Fuzzy World' is created._

# HDRI
Appears once world shader 'Fuzzy World' is created with 'Sky' in Scene Builder. Affects the lighting on 3d objects.

![HDRI](https://github.com/sagotoons/fuzzytools/blob/79ed91ff2613337ca6627ad13a237cfecc0af94d/images/SceneBuilder_HDRI_v2.png)

* **Rotation** - Rotation of the HDRI environment texture.
* **Strength** - Strength of the HDRI World shader.
* **Clamp Glossy** - Clamps the glossy parts of the HDRI. If non-zero, values closer to 0 clamp more. _(in blender 4.2, this option clamps everything)_