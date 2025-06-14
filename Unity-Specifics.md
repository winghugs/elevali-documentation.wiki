## Importing the FBX from Blender

You should be able to overwrite any of the FBX files as long as you don't make significant changes to the core armature, which will save the default FBX settings.

## Importing from scratch
After importing your FBX, you can set the FBX up to match the default Ele'vali by doing the following:
1. Under Import Settings in Model, make sure Read/Write is checked.
2. If you use fluff, uncheck "Legacy Blend Shape Normals" and then set "Normals" to "Import" and "Blend Shape Normals" to "None"
3. In rig, set the Animation type to Humanoid and set Avatar Definition to "Create from This Model"
4. Click "Configure"

By default, Unity doesn't quite set everything up automatically. We will also want to clamp the eye bones so that they don't rotate too much in-game when using something like eye tracking:
5. Make sure the Chest bone is under chest
6. Remove the references to the Toe bones (set to none)
7. Remove the references for the Jaw bone (set to none)
8. Click Apply
9. Click on Muscles and Settings
10. Open up "Head" and ten the four listed "Eye" bones
11. For both Eye Down-Up listings, set the minimum to -5 and maximum 7.5
12. For both Eye In-Out listings, set the minimum to -10 and maximum to 10
13. Click Apply and then Done

## Troubleshooting Armature Import Issues
If you find that your armature is messed up in-game, you may need to redo the FBX import settings. The easiest way to do this is:
1. Click on your FBX in the assets folder (default is under Elevali > FBX)
2. Click "Rig"
3. Make sure Animation Type is set to Humanoid
4. Switch the Avatar Definition dropdown from "Create From This Model" to "Copy From Other Avatar"
5. Do not select a source, and just hit "Apply"
6. Switch the dropdown back to "Create From This Model" and then follow the instructions for importing from scratch.