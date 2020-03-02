The core package is the only one you need to use this framework. It contains some basic VR features, like an event handler for the controllers inputs, a Raycast system, a helper to generate Haptic on your controllers, and a fading effect. You can find in this page a description of all those features, and how to use them.

# SetupVR and Friends
## What is that ?
SetupVR is the base GameObject you're going to need to use VR with this Framework. You can add it to your Scene by right clicking in your Scene > VRSF > Add SetupVR to Scene. Only one instance is required.

It contains 2 scripts, the [DeviceToLoadAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/DeviceToLoadAuthoring.cs)and the [VRObjectsAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/VRObjectsAuthoring.cs). Those scripts are the one setting up everything for you to use VR, by fetching the currently connected device and providing static variables. 

The SetupVR Object is Destroyed on Start, once the setup is completely done and the CameraRig object is unparented. 
SetupVR contains a few children, each one following the current VR setup for all SDKs : 
* _CameraRig_: The PlayArea of the user (called Guardian with Oculus). This is the object you need to move in the Scene if you want the user to change position or rotation. You can get a reference to this object by doing **VRSF_Components.CameraRig** once VRSF is Setup.
* _FloorOffset_: The difference between the floor Y position and the user's head. This is set to 1.8(meter), but you can adjust it depending on the Height of your players. You can get a reference to this object by doing **VRSF_Components.FloorOffset** once VRSF is Setup.
* _LeftController_: The object tracking the left controller in space. We use for this the TrackedPoseDriver provided by Unity. You can get a reference to this object by doing **VRSF_Components.LeftController** once VRSF is Setup.
* _RightController_: The object tracking the Right controller in space. We use for this the TrackedPoseDriver provided by Unity. You can get a reference to this object by doing **VRSF_Components.RightController** once VRSF is Setup.
* _VRCamera_: The object tracking the user's head in space. We use for this the TrackedPoseDriver provided by Unity. You can get a reference to this object by doing **VRSF_Components.VRCamera** once VRSF is Setup.

## How to use 
Just place it in your scene and everything will be setup automatically. If you want to test something special (for example, check the position of a World UI placed under the LeftController object compared to an Oculus Rift controllers model), you can chose to force a specific SDK using the parameters of the DeviceToLoadAuthoring.

## How it works 
[VRObjectsAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/VRObjectsAuthoring.cs) is checking that the references to the VR Objects listed above are correct on Awake. If not, we try to fetch it using tags.

[DeviceToLoadAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/DeviceToLoadAuthoring.cs) is checking which headset is connected, and load the requested SDK on Start. 
Once those two scripts are done, we fire a new event (**OnSetupVRReady**), set **VRSF_Component.SetupVRIsReady** to true, and destroy the SetupVR Object as it's not needed anymore.

You can check if the setup is done using those lines of code : 

```c#
private void Awake() 
{
    // Registration of your callback 
    OnSetupVRReady.Listeners += YourCallbackMethod;
}

private void OnDestroy() 
{
    // Unregistration of your callback, can be done in the callback itself technically
    OnSetupVRReady.Listeners -= YourCallbackMethod;
}

private void YourCallbackMethod(OnSetupVRReady _) 
{
    // your code here
}
```

## Utils
You can check the class [VRSF_Components](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Static_Class/VRSF_Components.cs) for some helpful methods, like how to set the user's position by moving the CameraRig using the VRCamera's position offset.

# User Input: Controllers Button Action Choser (CBRA)
## What is that ?
## How to use 
## How it works 

# Controllers Model
## What is that ?
## How to use 
## How it works 

# Fading Effect
## What is that ?
## How to use 
## How it works 

# Haptic
## What is that ?
## How to use 
## How it works 

# Raycasting
## What is that ?
## How to use 
## How it works 

# Laser Pointer
## What is that ?
## How to use 
## How it works 

# VR Simulator
## What is that ?
## How to use 
## How it works 