This page is dedicated to the setup of the package in your project. Please be sure to follow all those steps, or you might end up getting errors or features that aren't working properly.

# Third Party Softwares
- **Oculus Desktop** : App provided by Oculus to use the Oculus Rift or Rift S. Just download and follow [the setup form here](https://www.oculus.com/rift/setup/).
- **SteamVR** : Just download [Steam](https://store.steampowered.com/about/), and look for [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) on the Steam Store.
- **WMR Support for SteamVR** : If you want to use WMR Headset. Just look for [the support on the Steam Store](https://store.steampowered.com/app/719950/Windows_Mixed_Reality_for_SteamVR/).
- **Android Studio** : To use one of the Android Headset (Go, Quest, GearVR, Focus, ...). I always use [this article](https://medium.com/inborn-experience/how-to-build-an-app-for-the-oculus-go-from-start-to-finish-with-unity-cb72d931ddae) to be sure I'm not forgetting any component to make the Android Headsets work, just do what's written in the 4th point of the article. If you want to be able to use adb commands everywhere with Windows, don't forget to add the path to the adb.exe in your PATH Variable of your Environments Variables.


# Requirements
For Unity, you need to download Unity **2019.3 or later**, as it's required to be able to use the new Unity DOTS packages.

## Main Packages
To use this Framework, you gonna need the following Unity Packages. For the different versions, please check the [Release Page](https://github.com/Jamy4000/VRDF/releases), as I'm updating the Framework depending on the Unity packages versions:
- **The XR Legacy Input Helpers** : You can find it in the Package Manager from Unity (in Unity, Tab Window > Package Manager, in the Packages Window click on All Packages > XR Legacy Input Helpers > Install).
- **The Last Entities Package** : You can find it in the Package Manager from Unity (in Unity, Tab Window > Package Manager, in the Packages Window click on Advanced > Show Preview Packages, and then : All Packages > Entities > Install). I'm trying to update the code as soon as Unity update this package as well.
- **The Last Hybrid Renderer Package** : You can find it in the Package Manager from Unity (in Unity, Tab Window > Package Manager, in the Packages Window click on Advanced > Show Preview Packages, and then : All Packages > Hybrid Renderer > Install). I'm trying to update the code as soon as Unity update this package, as it's still in preview.
- **OPTIONAL : TextMesh Pro** : Only if you want to use the VR UI Extension. You can find it in the Package Manager from Unity (in Unity, Tab Window > Package Manager, in the Packages Window click on All Packages > TextMesh Pro > Install).

## VR Packages
You still need to import some VR Packages, depending on your needs, to use this framework. Those are found in the Package Manager from Unity :
- **Oculus (Desktop)** : If you want to use the Rift or Rift S Support
- **Oculus (Android)** : If you want to use the Oculus Go, Gear VR or Oculus Quest Support
- **OpenVR (Desktop)** : If you want to use the HTC Vive, HTC Focus or WMR Headsets (**WARNING :** MODELS FOR HTC FOCUS CONTROLLERS ARE NOT PROVIDED)

### Oculus GO, Oculus Quest, Gear VR and HTC Focus Specifities
If you need to build for a mobile platform, you need as well to download the Android Building support (File > Build Settings > Android) and to switch the platform to Android.

## Other Settings
- **VR Support** : In the Player Settings Window (Edit > Project Settings > Player), go to the last tab called XR Settings, set the Virtual Reality Supported toggle to true, and add the Oculus, OpenVR and None SDKs to the list. OPTIONAL: Set the Stereo Rendering Mode to Single Pass.
- **Scripting Runtime Version** : This one is normally set by default in the last versions of Unity, but we never know :  still in the Player Settings Window, go to the Other Settings tab and set the Scripting Runtime version to .NET 4.x Equivalent.

## Multiplayer Setup
To use the multiplayer features, please follow [the dedicated Wiki page](https://github.com/Jamy4000/VRDF/wiki/VRDF-Multiplayer-Extension) created for this purpose.



# Basic Setup

1. Create a new Empty project using Unity 2019.3.x or Higher (Check the [Releases Page](https://github.com/Jamy4000/VRDF/releases) for specific Unity Version)
2. Import the different packages and setup the stuffs listed in the Requirements and Third Party Softwares above.
3. Import [the VRDF_Core package](https://github.com/Jamy4000/VRDF/releases)
4. Import the other [VRDF extension packages](https://github.com/Jamy4000/VRDF/releases) you need ([Move Around](https://github.com/Jamy4000/VRDF/wiki/VRDF-MoveAround-Extension) or [UI](https://github.com/Jamy4000/VRDF/wiki/VRDF-UI-Extension). For [the Multiplayer Extension](https://github.com/Jamy4000/VRDF/wiki/VRDF-Multiplayer-Extension), please check the documentation before importing it, as you need Photon ENgine in your project first.)
5. Go to Edit > ProjectSettings > Input and use the Preset button on the top right corner to set the Inputs Keys using the preset included in the Core Package from VRDF
6. Go to Edit > Player > Project Settings > XR Settings and tick the "Virtual Reality Supported" checkbox
7. Add the Oculus SDK, OpenVR SDK, and None (for the Simulator)
8. Remove the MainCamera, it's gonna be created on the next step.
9. Add SetupVR in your scene (Right click in Scene View > VRDF > Add SetupVR in Scene)
10. Set the Start Position of your player by changing the transform of the CameraRig object
11. You should be good to go !