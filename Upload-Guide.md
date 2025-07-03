### Prepping the Project
The Ele'vali requires some packages to function properly. Poiyomi and VRCFury are required, with GoGoLoco and VRCFT available as well should you want face tracking or GoGoLoco installed.

For simplicity, I would heavily recommend using the [VRChat Creator Companion](https://vcc.docs.vrchat.com/) to import everything. It reduces a lot of issues. If you're using Linux, I would recommend [ALCOM](https://vrc-get.anatawa12.com/en/alcom/) [(AUR Link)](https://aur.archlinux.org/packages/alcom-bin)

You can add all of the following repositories to make it easier - you will need the following:

REQUIRED:
* VRChat SDK Base/Avatars (comes with VCC)
* Poiyomi Toon Shader - https://poiyomi.github.io/vpm/index.json
* VRCFury - https://vcc.vrcfury.com/

REQUIRED FOR FACE TRACKING ONLY:
* VRCFT - Jerry's Templates - https://adjerry91.github.io/VRCFaceTracking-Templates/index.json

OPTIONAL:
* GoGoLoco - https://spokeek.github.io/goloco/index.json
* Avatars 3.0 Manager (if you want to test pattern colors in editor)
* Av3Emulator (if you want to test pattern colors in editor)
* (Linux) Linux VRChat SDK Patch - https://befuddledlabs.github.io/LinuxVRChatSDKPatch/index.json

You can add each repository to the Creator Companion or ALCOM directly so that you don't have to worry about updates.

After those are all installed, feel free to import the Unity package.

### Uploading
If you do not want face tracking, remove the "VRCFury - Face Tracking..." prefab, and if you do not want GoGoLoco - go ahead and remove that as well. Keep everything else intact, and you should be good to upload once you've made your changes.

I would highly recommend checking out the [Customizable Patterns Systems](https://github.com/winghugs/elevali-documentation/wiki/Customizable-Patterns-System) for easy customization.