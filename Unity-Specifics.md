## Importing the FBX from Blender

You should be able to overwrite any of the FBX files as long as you don't make significant changes to the core armature, which will save the default FBX settings.

### Importing from scratch
After importing your FBX, you can set the FBX up to match the default Ele'vali by doing the following:
1. Under Import Settings in Model, make sure Read/Write is checked.
2. If you use fluff, uncheck "Legacy Blend Shape Normals" and then set "Normals" to "Import" and "Blend Shape Normals" to "None"
3. In rig, set the Animation type to Humanoid and set Avatar Definition to "Create from This Model"
4. Click "Configure"

By default, Unity doesn't quite set everything up automatically. We will also want to clamp the eye bones so that they don't rotate too much in-game when using something like eye tracking:
1. Make sure the Chest bone is under chest
2. Remove the references to the Toe bones (set to none)
3. Remove the references for the Jaw bone (set to none)
4. Click Apply
5. Click on Muscles and Settings
6. Open up "Head" and ten the four listed "Eye" bones
7. For both Eye Down-Up listings, set the minimum to -5 and maximum 7.5
8. For both Eye In-Out listings, set the minimum to -10 and maximum to 10
9. (Optional, recommend for Slime users) For each Leg, click on "Foot Twist In-Out," set the minimum to -15 and maximum to 15.
11. Click Apply and then Done

### Troubleshooting Armature Import Issues
If you find that your armature is messed up in-game, you may need to redo the FBX import settings. The easiest way to do this is:
1. Click on your FBX in the assets folder (default is under Elevali > FBX)
2. Click "Rig"
3. Make sure Animation Type is set to Humanoid
4. Switch the Avatar Definition dropdown from "Create From This Model" to "Copy From Other Avatar"
5. Do not select a source, and just hit "Apply"
6. Switch the dropdown back to "Create From This Model" and then follow the instructions for importing from scratch.

## Material/Texture Specifics
I would really recommend using the defaults provided in the base Unity package for the materials and just overwrite the texture files if you're doing a re-texture.

I would also recommend setting up your materials by dragging them into the material slots on the inspector when you select "Body" from the left dropdown, otherwise you'll have a rough time with the eyes.

### Maps
The packed maps are specifically configured to use the "Unity HD Render Pipeline (Metallic Standard)" preset in Substance Painter. Ambient Occlusion is on the green channel, Metallic is red, Smoothness is Alpha. Ambient Occlussion is only used on the body, and is static. If you do plan on using realistic shading, I would recommend baking a more aggressive AO in Blender or SubstancePainter.

### Eyes
The pupils/black of the eyes are on the Body material and the iris/scelera of the eyes is done in it's own material. The eyes use a fade transparency render to get the gradual effect while still keeping the mesh malleable with blendshapes and achieving the reflective quality that the Ele'vali eyes have - the only way to make the fade transparency work is by having the pupils and irises on different materials. Please consider this when texturing.

## Gestures, Toggles, and Menu - VRCFury
For ease of editing and usage, this avatar uses VRCFury to control toggles as well as adding the gesture FX layer. For all gesture parameters and menus, you can find the Gestures object which shows both the parameters and FX controller that the gestures use - editing that FX controller is just for gestures so you won't need to do much guesswork.

### Creating a custom gesture
If you don't use facetracking and want to create a gesture of your own using the facetracking blendshapes you can do this pretty easily with VRCFury's record feature protecting you from messing up your animator:
1. Add a new VRCFury toggle anywhere (this will be removed later)
2. Be sure that the Animation window is open and focused
3. On the Toggle item, click Add and then Animation.
4. Click record and find a place to put your animation for the gesture (there is an animations>gestures folder in the Ele'vali main folder)
5. Click on "Body" and adjust the blend shapes until it makes the gesture you want
6. Click the red record button to stop recording.
7. In the "Gestures" object, click on the FX layer to open it.
8. Pick a gesture in right or left hand, and then select the gesture you want to change, eg. Fist on the left hand.
9. Under "Motion" place your new animation.

### Body toggles
For each body customization toggle, you can find the associated menu item under the BodyToggles object. If you don't want a specific toggle, feel free to set the associated blendshape in the Body mesh, and delete the toggle you don't need.