**BlendOutNormals:** If enabled, the normals are gradually lerped to be vertical at large distance. This reduces flickering that otherwise would be visible in the distance on the water surface.

**FoamNoise:** If enabled, the foam texture is modulated randomly so that it is not repeating any more. Enable this only if you need it, as it costs some performance.

**GerstnerWaves:** Here you can disable the Gerstner waves. Useful for debugging.

**NoiseInvert:** Inverts the noise that is used for the foam modulation. Can be useful for debugging.

**DetaiNormalMapMultiplier:** Scales the UVs of the detail normal map.

**DetailNormalSpeed:** Changes the speed of the detail normal map animation.

**DetailNormalStrength:** Modifies the intensity of the detail normal map. Set to 0.0 to disable the detail normal map and to get get a smooth water surface.

**FoamBlendRadius:** Distance at which the foam is blended out.

**FoamIntensity:** Influences how much foam is visible. Set to 0.0 to disable foam.

**FoamMultiplier:** Scales the UVs of the foam texture.

**FoamSpeed:** Changes the speed of the foam animation.

**FresnelExponent:** Exponent of the Fresnel node that is used for Base Color.

**Metallic:** Metallic Material Input

**NoiseRotation:** For foam modulation, two foam textures are scaled, rotated, and blended together. This paremeter sets the rotation angle (0-1).

**NoiseSize:** Influences the size of the noise that is used for modulation of the foam texture.

**NormalsBlendRadius:** Distance at which the normals are blended out.

**NormalsStrengthDistance:** This is the alpha value for blending out the value. 0.5 means that the strength of the normals is reduced by factor 0.5

**RoughnessBlendRadius:** Distance at which the change in Roughness occurs.

**RoughnessMax and RoughnessMin:** Foam has a higher roughness than water. Use these parameters to set the maximum and minimal roughness values.

**SecondTextureScale:** For foam modulation, two foam textures are scaled, rotated, and blended together. This parameter defines the scale of the second texture.

**ColorBright and ColorDark:** Changes the base color of the water surface.

**FarFoamColor:** When the foam is blended out, it is replaced with this color.

| ![](https://github.com/Theokoles/PhysicalWaterSurface/blob/master/img/WaterMaterialParameters.png) |
|:--:| 
| Material Instance Parameters |