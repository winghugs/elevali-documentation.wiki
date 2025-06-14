## Exporting

The current blend file contains the Body mesh, and two fluff meshes. If you don't want any fluff, just delete the two fluff meshes and export with default settings.

If you want fluff, unhide the fluff that you'd like - heavy or light. Hold CTRL and select first the fluff and then the Body mesh, then hold CTRL and hit J. This will combine the meshes. Delete the other fluff mesh, and you should be good to export with default settings. Make sure the Body mesh is just named "Body"

The blend file is designed specifically to be used as is, with the default FBX export settings in Blender 4. There is a scale transform that has not been applied set at .22 of the max height, do not apply it or it will mess up the extra assets in the Unity project.

## New Fluff Blendshapes

You can technically edit blendshapes with the fluff (after it is joined) - however it will very quickly be messed up if the blendshapes are too extreme. Generating the fluff is a long, involved process using proprietary tools that cannot be shared, but you can add new blendshapes if you're willing to do some manual work.

1. Make sure the fluff is still in a separate mesh.
2. Add a "Surface Deform" modifier to the fluff. Use the Body mesh for the reference, and click "Bind" towards the bottom.
3. For every new shape you want to add, set that blendshape to 100% on the Body mesh, and then back on the fluff mesh, click the drop down near the right side of the modifier, and then click "Save as shape key."
4. The new shape key should be called "Surface Deform" - just rename it to the exact same name as is on the body mesh.

You may need to correct some shape keys, specifically regarding the ears and shoulders, should the surface deform pick up fluff it's not supposed to.

_If you are a creator looking to create something specific for the Ele'vali and need new fluff generated, please feel free to reach out to me and I'll see if I can generate something for you._