## Mixing and Matching Patterns

Ele'vali comes with a system where you can dynamically change patterns and colors, and add your own without creating additional materials. This page will guide you through making the Ele'vali yours using built in tools, as well as making your own patterns that can be used in this system.

### Testing Patterns
Open the scene titled "Elevali_Customizable" located in Assets > Elevali, this should give you a scene with a jet black ele'vali where you can test patterns.

The jet black model can be used to test patterns to see which you'd like to use. You can drag and drop patterns from the Elevali > Customizable > Textures > Patterns folders, each folder shows the materials the patterns are designed for.

All of the patterns are done through the Decals system in Poiyomi, with four pattern slots available, Decal 0, 1, 2, and 3.

### Customizing your avatar for color controls in-game
Because of the shader and animation implementation, all decal slots will be linked - meaning for example when you control the RGBA ingame, all patterns in the Decal 0 slot will be adjusted for all parts with the decal 0 slot filled.

To test out patterns on the test model, open the PATTERN TEST prefab and then click on "Body" - after Body is in your inspector, I would recommend clicking on the lock in the top right corner so you don't have to keep clicking back on it. Be sure to unlock when you're done.

In the Body inspector near the bottom, you'll see a list of materials. The Body, Crest, Tail, and Wing materials are what you'll modify. You can find the decal options under Color and Normals > Decals - the decals are what we will be using to make the colors adjustable.

The pattern options available are Elevali > Customizable > Textures > Patterns. All you will need to do is drag the pattern to the Decal slot - shown below - for each of the four decal slots that you want filled in Body, Crest, Tail, and Wings.
![image](https://github.com/user-attachments/assets/035020c1-f68d-4555-8a4f-b5c84fc880a7)

Feel free to mix and match! You can change the colors so you can see the separation while you're picking out patterns. Note that the pattern displayed on top will be in reverse order - so the order from top to bottom is 3 > 2 > 1 > 0. Advanced users may consider playing with the mixing options to blend the patterns together in unique ways.

Once you have picked out the patterns you'd like to use, go ahead and disable the PATTERN TEST prefab and enable the customizable model with the fluff you'd like to use. It will show up as bright red, this is normal.

Just drag and drop the patterns you want and you'll be able to adjust them in-game! It is normal for them to appear red and white in Unity. 

