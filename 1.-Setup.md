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