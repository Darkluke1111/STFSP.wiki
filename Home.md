# STFSP

Github Project for STFSP (Skyrim Tools for Substance Painter), a collection of tools, assets and shaders that make creating textures for Skyrim models easier and faster.

## Tools contained in this Project

1.  A glsl shader which is built after the shader NifScope uses to render models similar to how skyrim does it. This means it will also use different channels than your standart SP project. The most important skyrim shader types are supported:
    -  Default
    -  Environment
    -  Glow
    Transparency is supported aswell. This shader is the basis for the other tools, which means that most of the other tools will not work properly for SP's default shader/channel setup.
 2.  An export preset for SP that can be used to export your finished textures into the texture maps that skyrim uses.
 3.  A project template to be used as basis for skyrim SP projects. It sets up things like channels, default shaders and other settings.
 4.  A python plugin which provides additional texture export options and also converts the exported textures into dds format with the recommended codec
for each kind of texture.

## Installation

In the past, I recommended copying all files into the respective default locations so that SP can find them. This is still possible but I found that adding extra asset/plugin folders is faster and also keeps the skyrim stuff separated from the other stuff you might have in your asset/plugin folders. This also makes updating and versioning with git much easier. This is how it works:

1. Link the assets directory to SP
   > To do this, open SP, make sure that there is no actual project open, and follow Edit -> Settings -> Libraries and add a new library location with a name of your choice and the path of the assets folder in here. 



2.  Link the plugins directory to SP
    > I recommend adding the python folder in this repository to the Substance Painter plugins path environment variable. Documentation on how to do this can be found [here](https://substance3d.adobe.com/documentation/ptpy/tutorials/loading-external-python-plugins).

3.  Add additional resources that are not provided here if needed
    > This means you most likely want to download resources like environment HDRIs for the shader from the [Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/44400). The HDRIs go into .../assets/environments/

## Project Setup
To start a new project suited for this toolset open the 'New Project' dialog and select the 'Custom_Skyrim_Shader_Template' template. Using this template will set up everything for you. Select your model and you should be ready to go. You can change the project resolution if you want but I recommend leaving 'Normal Map Format' on 'DirectX' and leaving 'Compute Tangent Space Per Fragment' unchecked since those are the right settings for Skyrim.

![new_project](https://i.imgur.com/OLWlahb.png)

## Skyrim Shader
Most of the Shader Settings correspond to Skyrim's BSLightingShaderProperty Settings. If you tweak these settings in SP to your liking, you should be able to just copy those settings over into your final .nif and get a very similar look.

In the Lighting Parameters, you can change the position of the light or enable frontal lighting, which binds the light position to the camera. 
You can also change the diffuse and ambient components of the light. These should however remain on their default values to achieve a good preview of your model in the game.

![shader_settings](https://i.imgur.com/avahiY0.png)

## Texture Channels
A brief description of all the texture channels of this shader and their equivalent in Skyrim. Keep in mind that Skyrim's shaders are a bit more restrictive than this shader. You can't have a mesh with both, glow and environment reflections in Skyrim for example.

![channels](https://i.imgur.com/4gei8pw.png)

### Diffuse
A basic RGB Diffuse texture, that corresponds 1:1 to Skyrim's RGB channels of the diffuse texture in texture slot 0.

### Normal and Height
The Normal and Height channels are used to generate the final normal texture of your mesh. (The height channel is converted into a normal map and then blended together with the normal channel). The result is used in Skyrim in the RGB channels of the normal map in texture slot 1.

### Opacity
Is a greyscale map and is used to make parts of your mesh transparent. It corresponds to the alpha channel of Skyrim's diffuse texture in texture slot 0. Keep in mind that you need to enable transparency in the shader settings to enable it in SP and that you need a NiAlphaProperty on the TriShape in the .nif.

### Emissive
An RGB texture that specifies the glow of your mesh. It corresponds to Skyrim's glow texture in texture slot 2. Keep in mind that you need to enable glow in the shader settings to enable it in SP and that you need to switch to the glow shader type in your .nif as well as enable the 'glow' flag in the shader flags.

### Specular Level
A greyscale map that is used to specify the strength of specular reflections on your mesh. It corresponds to the alpha channel of Skyrim's normal map in texture slot 1. Make sure your specular color is NOT black and your specular strength, as well as specular glossiness, are both higher than 0 in the SP shader settings and in the shader settings of your .nif. Otherwise, there won't be any visible specular highlights at all.

### Reflective
A greyscale map that is used to specify the strength of environmental reflections on your mesh. It corresponds to the RGB channels of Skyrim's environment map in texture slot 5. Make sure the environment strength in the shader settings is higher that 0. Also, make sure you select the Environment shader type as well as the 'Environment Mapping' flag in the shader settings of your .nif.

### MaterialMapping (New in v6)
This texture isn't exported to nor used by Skyrim. Its single purpose is to allow for different metal textures inside a single Substance Painter texture set. In the shader settings, there are 3 colors named 'Material ID #' with accompanying texture select boxed named "Environment HDRI #". You don't have to change the colors, but you might want to select the HDRIs that should be used for the cubemap reflections. Now you can paint into the MaterialMapping channel with one of the three Material ID colors and the shader will use the corresponding HDRI for the cubemap reflections in those places. If you don't need multiple different cubemap reflections, just use a fill layer to fill the entire MaterialMapping channel red (which should be the default color for "Material ID 1" and select your HDRI in "Environment HDRI 1". Afterwards ignore all the other stuff.

![material_mapping](https://staticdelivery.nexusmods.com/mods/1704/images/44400/44400-1635160672-1620808686.png)

## Cubemaps and Environmental Reflections
Skyrim uses cubemaps to simulate environmental reflections. Unfortunately, SP does not support Skyrim's cubemaps, so I use HDRIs instead. To get a proper preview of reflective materials in SP yo

u need to select an HDRI that matches the cubemap you plan to use in-game. HDRIs for Skyrim's cubemaps are provided in the optional download section on the [Nexus page](https://www.nexusmods.com/skyrimspecialedition/mods/44400). There is also a blend file for converting cubemaps into HDRIs.

## Having separate shader instances for each texture set
You can select shaders on a per-texture-set basis in SP. This makes it possible to have a separate shader instance with different settings for each texture set. The texture set shader can be changed in the texture set settings.

![add_shader_instance](https://i.imgur.com/B0W7j3q.png)
