## Mixing and Matching Patterns

Ele'vali comes with a system where you can dynamically change patterns and colors, and add your own without creating additional materials. This page will guide you through making the Ele'vali yours using built in tools, as well as making your own patterns that can be used in this system.

### Testing Patterns
Open the scene titled "Elevali_Customizable" located in Assets > Elevali, this should give you a scene with two Ele'vali models - one red and white, and one jet black.

The jet black model can be used to test patterns to see which you'd like to use. You can drag and drop patterns from the Elevali > Customizable > Textures > Patterns folders, each folder shows the materials the patterns are designed for.

All of the patterns are done through the Decals system in Poiyomi, with four pattern slots available, Decal 0, 1, 2, and 3.

### Customizing your avatar for color controls ingame
Because of the shader and animation implementation, all decal slots will be linked - meaning for example when you control the RGBA ingame, all patterns in the Decal 0 slot will be adjusted for all parts with the decal 0 slot filled.

If you want a slot to be static, you can manually set the color and right click the text that says "Color" and uncheck "Animated (when locked)" to prevent it from changing color in-game when the dial is set - you can do the same with emissions if you want those not to be linked. If you do this, you will want to set the color and emission values that you'd like manually in Unity, rather than in game.



