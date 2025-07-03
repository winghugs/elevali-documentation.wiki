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

Just drag and drop the patterns you want and you'll be able to adjust them in-game! It is normal for them to appear white in Unity, they will still be adjustable. Read the next section if you want them to be in your colors immediately while still having access to the color change options.

#### Setting defaults and names for your adjustable patterns (Optional)
It is highly recommended to have the avatar emulator installed for this process so you don't have to login to tweak.

If you want your avatar to default to your chosen colors if it gets reset, you will need to set the sliders to default to your values. You can play around with colors in the avatar emulator - accessed by hitting the play button near the top of the scene window - and then write down the values for each. Any changes you make in the avatar emulator will not be applied to the model afterwards, so keep that in mind.

Once you have the defaults you want written down for the base and each pattern, open up the ColorCustomizationMenus object in the prefab.

![image](https://github.com/user-attachments/assets/271b6468-3fcc-43ce-a0ae-0d41021e1c70)

In the Inspector, you'll see the a bunch of VRCFury toggles. The items you'll want to look at for each pattern is the Menu Path and Default% slider. In the Menu Path you'll see what it adjusts in the final two slashes - the decal it's adjusting and the value.

If you want the menu item's name changed in-game, change the Decal(#) in the menu path for each toggle in the prefab. Make sure all of the slashes are the same and the last item also stays the same. For example, if you want Decal3 to be changed to the name Specs - this is what it will look like:

BEFORE

![image](https://github.com/user-attachments/assets/0151c614-7ce1-40b0-a2d9-839a67471ca8)


AFTER

![image](https://github.com/user-attachments/assets/48da81e4-f3f8-44e8-b8e6-bb851ba2d312)

In order to get your colors to default to what you did in the emulator, adjust the sliders to match the value's you've written down.

For example, if you want Decal3 to be set to Red 40, Green 50, Blue 0, Alpha 45, and Emission 0 - it will look like this:

BEFORE

![image](https://github.com/user-attachments/assets/3ef77622-e1e9-47aa-ba14-8c0f3ab453ff)

AFTER

![image](https://github.com/user-attachments/assets/95d30df7-df8e-4cf7-930a-f24296e8cf09)


Do this for each decal and you should be good to go. **Adjusting the defaults here does not change it in the Unity preview, but will change it in the avatar emulator, so click play to see your changes.**

### Setting static patterns
If you want to adjust the patterns and keep them set without the ability to change them in-game, follow the above guide - but instead of adjusting defaults, you'll want to make the adjustments in the materials themselves. To do this, click on Body in the prefab, and head back to the material list on the bottom. Unlock the materials, and in the Color and Normals section, you can use the Color Adjust menu to adjust your base color - the sliders that would normally be in-game have a green A next to them. You can make the same adjustment in the Decals section.

For each item with the A next to it, right click the item name and uncheck Animated - this is optional but will make your avatar slightly more efficient.

Once you've dialed in your colors, be sure to lock in the materials. **You will also need to delete the ColorCustomizationMenus if you kept the values animated or none of your defaults will apply ingame.**