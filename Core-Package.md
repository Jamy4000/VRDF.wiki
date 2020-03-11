The core package is the only one you need to use this framework. It contains some basic VR features, like an event handler for the controllers inputs, a Raycast system, a helper to generate Haptic on your controllers, and a fading effect. You can find in this page a description of all those features, and how to use them.

# SetupVR and Friends

## What is that ?
SetupVR is the base GameObject you're going to need to use VR with this Framework. You can add it to your Scene by right clicking in your Scene > VRSF > Add SetupVR to Scene. Only one instance is required.

![Add SetupVR](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/SetupVR/AddSetupVRToScene.png)


It contains 4 scripts:
* _[DeviceToLoadAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/DeviceToLoadAuthoring.cs)_: Fetch the current connected device and setup everything in static variables ([VRSF_Components](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Static_Class/VRSF_Components.cs)). When done, raise the event OnSetupVRReady.
* _[VRObjectsAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/VRObjectsAuthoring.cs)_: Assign the scene's references of the VR Objects (CameraRig, Controllers, VRCamera, FloorOffset) to [VRSF_Components'](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Static_Class/VRSF_Components.cs) variables.
* _[SimulatorMovementsAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SimulatorMovements/Authoring/SimulatorMovementsAuthoring.cs)_: Create the entity to move the user in the scene with arrows or WASD when using the simulator. If the user use a VR Device, this script is destroyed without creating any entity.
* _[SimulatorRotationAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SimulatorMovements/Authoring/SimulatorRotationAuthoring.cs)_: Create the entity to rotate the user in the scene with the Right Click when using the simulator. If the user use a VR Device, this script is destroyed without creating any entity.


The SetupVR Object is Destroyed on Start, once the setup is completely done and the CameraRig object is unparented. 
SetupVR contains a few children, each one following the current VR setup for all SDKs : 
* _CameraRig_: The PlayArea of the user (called Guardian with Oculus). This is the object you need to move in the Scene if you want the user to change position or rotation. You can get a reference to this object by doing **VRSF_Components.CameraRig** once VRSF is Setup.
* _FloorOffset_: The difference between the floor Y position and the user's head. This is set to 1.8(meter), but you can adjust it depending on the Height of your players. You can get a reference to this object by doing **VRSF_Components.FloorOffset** once VRSF is Setup.
* _LeftController_: The object tracking the left controller in space. We use for this the TrackedPoseDriver provided by Unity. You can get a reference to this object by doing **VRSF_Components.LeftController** once VRSF is Setup.
* _RightController_: The object tracking the Right controller in space. We use for this the TrackedPoseDriver provided by Unity. You can get a reference to this object by doing **VRSF_Components.RightController** once VRSF is Setup.
* _VRCamera_: The object tracking the user's head in space. We use for this the TrackedPoseDriver provided by Unity. You can get a reference to this object by doing **VRSF_Components.VRCamera** once VRSF is Setup.

![SetupVR and Friends](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/SetupVR/SetupVRAndFriends.png)


## How to use 
Just place it in your scene and everything will be setup automatically. If you want to test something special (for example, check the position of a World UI placed under the LeftController object compared to an Oculus Rift controllers model), you can chose to force a specific SDK using the parameters in DeviceToLoadAuthoring.


## How it works 
[VRObjectsAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/VRObjectsAuthoring.cs) is checking that the references to the VR Objects listed above are correct on Awake. If not, we try to fetch it using tags.

[DeviceToLoadAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Components/DeviceToLoadAuthoring.cs) is checking which headset is connected, and load the requested SDK on Start. 
Once those two scripts are done, we fire a new event (**OnSetupVRReady**), set **VRSF_Component.SetupVRIsReady** to true, and destroy the SetupVR Object as it's not needed anymore (CameraRig is put at the root of the scene once the setup is done).

You can check if the setup is done using those lines of code : 

```c#
private void Awake() 
{
    // Registration of your callback 
    OnSetupVRReady.Listeners += YourCallbackMethod;

    /* If you are not sure that SetupVR will already be setup when you add your listener (meaning that your method won't be called)
     * You can use this Method. It check if SetupVR is already setup, and if so, it raise your method. 
     * If not, it register your listener as intended.
    */
    // OnSetupVRReady.RegisterSetupVRResponse(YourCallbackMethod);
}

private void OnDestroy() 
{
    // Unregistration of your callback, can be done in the callback itself technically
    OnSetupVRReady.Listeners -= YourCallbackMethod;

    /* 
     * If you used OnSetupVRReady.RegisterSetupVRResponse(YourCallbackMethod), it is strongly adviced to use this method to unregister your callback.
     */
    // OnSetupVRReady.UnregisterSetupVRCallback(YourCallbackMethod);
}

private void YourCallbackMethod(OnSetupVRReady _) 
{
    // your code here
}
```


## Utils
You can check the class [VRSF_Components](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/SetupVR/Static_Class/VRSF_Components.cs) for some helpful methods, like how to set the user's position by moving the CameraRig using the VRCamera's position offset.



# VR Simulator
## What is that ?
The VR Simulator is a debug feature to test your VR features without using a Headset. It's automatically activated if no VR Device is connected to your computer. This is quite helpful when you simply want to try basic stuffs, like UI, AI Behaviors, or CBRA Responses for example ([see section below](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#user-input-controllers-button-action-choser-cbra)).


## How to use 
The Simulator is a basic feature, always present in VRSF. You don't need to do anything to use it.


## Setup basic parameters
### Simulator Movement Authoring
If you want to change the Keyboard Keys used for moving around, change the Vertical and Horizontal variable of the InputManager (Edit > ProjectSettings > Inputs). 

A few other parameters (speed, acceleration, ...) are available on the script, just check it under the SimulatorMovementsAuthoring component placed on SetupVR.

If you don't want to move using the user inputs, just remove the SimulatorMovementsAuthoring component. 

### Simulator Rotation Authoring
If you want to use another key than the Right Click for the Simulator Rotation, you need to change the code as it's a Hard Coded feature. The script is called [SimulatorRotator.cs](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/Simulator/Movements/Systems/SimulatorRotator.cs) and is situated under the Assets/VRSF/Core/Scripts/Simulator/Movements folder.

A few other parameters (speed, acceleration, ...) are available on the script, just check it under the SimulatorRotationAuthoring component placed on SetupVR.

If you don't want to rotate using the Right Click, just remove the SimulatorRotationAuthoring component. 

## Setup a Simulator Button Proxy
To simulate user Inputs, you have to place a SimulatorButtonProxyAuthoring (SBPA) component next to a [PointerClickAuthoring](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#vr-interactions) or next to a [CBRA component](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#user-input-controllers-button-action-choser-cbra). 

When adding one of these prefabs to the scene (Hierarchy > VRSF > Utils > Add CBRA Object OR Hierarchy > VRSF > Raycast, Laser and VR Clicker > Add Raycaster with Laser and Click Feature), a SBPA is placed by default on the object. You can remove it if you do not need it, or simply let the Keyboard/Mouse key to None.

## How it works 
### Movements and Rotation
The Movements and Rotation authoring scripts (placed on SetupVR by default) are creating the entities with the necessary components to make the Simulator Systems work, and pass them the parameters provided in the Editor.

The movement system is just checking if there's an Input given by the user that correspond to the "Vertical" and "Horizontal" variable of the Input Manager. If so, it moves the CameraRig based on those inputs and on the acceleration and speed variables provided in the Authoring script.

The rotation system is simply checking if there's an Input given by the user that correspond to the mouse Right Click (by default). If so, it rotate the CameraRig based on this input and on the speed variable provided in the Authoring script.

### Inputs
The inputs for the simulator are, as specified above, handled by the SimulatorButtonProxy scripts. When the SBPA is setup correctly next to a CBRA or a PointerClickAuthoring script, and those components have created the corresponding entity, we call its method AddSimulatorButtonProxy. This script will add to the created entity 2 new components, the SimulatorButtonProxy which contains the button to simulate (precised in the VRInteractionAuthoring script), and, depending on the case, a SimulatorButtonKeyCode or a SimulatorButtonMouse component, containing the Key we're using to simulate the VR Button.

Once those are setup, the different systems run (one for the Keyboard Buttons, one for the Mouse Buttons), checking the User Input.

If an input appear, we add a StartClickingEventComp or a StartTouchingEventComp (still depending on what type of Interaction Type you gave in the VRInteractionsAuthoring script). This component will be removed either by a CBRA System or a PointerClick System.

If a key/mouse button goes up, we add a StopClickingEventComp or a StopTouchingEventComp (still depending on what type of Interaction Type you gave in the VRInteractionsAuthoring script).



# User Input: [Controllers Button Action Choser (CBRA)](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/CBRA/Components/ControllersButtonResponseAssigner.cs)


## What is that ?
The CBRA component help you setup Event Listeners to a user clicking on one of the Controller's button. It's using a mix of MonoBehaviour for Authoring, ECS to check for inputs, and UnityEvents to let you link a method to a user's input. 


## How to use 
All you need to do is place a CBRA Component in your scene (Hierarchy > Right Click > VRSF > Utils > Add CBRA Object) and setup the required parameters in the VRInteractionsAuthoring script. 

![CBRA Setup](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/CBRA/AddCBRAToScene.png)

![VRInteractions](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/CBRA/VRInteractionAuthoringExample.png)

Once you're done, no error should be shown in the VRInteractionsAuthoring Inspector, and you can now setup the responses. 
To do that, look at the bottom part of the CBRA Component, and check the box "Display UnityEvents for Click/Touch Events". 
You should now see all the UnityEvents you asked for in the inspector.

![CBRA Events Example](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/CBRA/CBRA_Events.png)

**WARNING**: The CBRA Object WILL BE DESTROYED WHEN SETUP. Be sure to place nothing as children of this object, and to put the script containing the response to the UnityEvents on another GameObject.
 

## How it works 
The CBRA Systems are build on top of [the VRSF Input System](https://github.com/Jamy4000/VRSF_DOTS/tree/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/Inputs). We create a new Entity containing the BaseInputCapture, a Hand Tag (LeftHand or RightHand), a specific Button Tag, a CBRA Tag, and a ControllersInteractionType. On top of that, we add all of the UnityEvents Responses to [DelegateHolder Dictionaries](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/CBRA/Static_Class/CBRADelegatesHolder.cs), so all system can get them at any moment and raise them when necessary.

When the Input Systems notice an activity from the User, it adds a StartTouchingComponent or StartClickingComponent to the entity (depending on the interaction type specified in the VRInteractionsAuthoring). 

The CBRAStartClickingSystem / CBRAStartTouchingSystem are then activated, as an entity is matching their filter. They check which entities match the type of interaction using the Interaction Component they have ([Full list here](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/Enums/EControllersButton.cs)), and check as well if the corresponding Action Dictionary in CBRADelegatesHolder has this entity as key. If so, it means there's at least one Listener to this interaction, so we raise the event. 

The IsClicking/IsTouching Systems and StopTouching/StopClicking Systems work exactly the same, except that IsClicking/IsTouching Systems are running as long as the entity's component BaseInputCapture has its corresponding bool (IsClicking/IsTouching) set at true.



# Controllers Model
## What is that ?
This feature help you instantiate a specific mesh for each controller based on the Hand provided in the Inspector. You can yourself set specific meshes and position/rotation offset depending on the VR Device loaded, all you need to do is modify the ControllersMeshLister VRControllers list in the Inspector.

![Add Controller to Hierarchy](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/Controllers/RightControllerExample.png)


## How to use 
Right Click in your Hierarchy > VRSF > Controllers > Right / Left Controllers depending on the Hand you want to set. 

![Add Controller to Hierarchy](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/Controllers/AddControllerToHierarchy.png)

If you want to parent the generated prefab to the same parent as the newly generated ControllerModel prefab, just set the Hand in the ControllersMeshAuthoring to None. If you let it at Right or Left Hand, it will use the Right / Left Hand placed under CameraRig/FloorOffset as parent.

## How it works 
We simply wait for VRSF to be done with its setup, and generate the mesh based on the detected VR device. It is then parented to the Hand corresponding to the one chosen in the ControllersMeshAuthoring script.

Once done, we either destroy the script ControllersMeshAuthoring or the gameObject based on the "_destroyOnSetup" variable.



# Fading Effect
## What is that ?
The fading effect is a feature often seen in Video Games letting you create a blend from black screen to your environment, or the other way around (from environment to black screen). 
 
## How to use 
### Add in your Scene
First of all, place a CameraFade component in your scene using the VRSF menu in Hierarchy (Right Click in Hierarchy > VRSF > Utils > Add Camera Fader).

![Add Camera Fader to Scene](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/FadingEffect/AddCameraFaderToScene.png)

The newly created gameObject should automatically be placed under the first available camera in your scene. 

**WARNING** Only one CameraFader can be placed in each scene.

### Setup Variables
You then have the possibility to modify a few variables, here's the description for each one of them:
* _CameraFadeSpeed_: This is the base speed at which the fade in / fade out effect is going. A higher value make the fading effect go faster. This value can be override per event, check the StartFadingOutEvent and StarFadingInEvent below for more info.
* _DestroyEntityOnSceneUnloaded_: Should the Camera Fader Entity be destroyed when switching the Active Scene ? We suggest to let this value at true as it may provoke unexpected behavior otherwise.
* _PlanePrefab_: The Mesh that is displayed in front of the user to obstruct its vision. We would suggest to let it as default value.
* _FadeMaterial_: The material placed on the mesh to fade out. You could for example change the color of the material to change the way the fading effect is looking. We suggest to let the shader as UI>Unlit>Transparent, as the code is based on that.
* _FadeInOnSetupVRReady_: Should the screen be black on Start and fade in after the timer as reached TimeBeforeFirstFadeIn seconds (see below). If set at false, the scene will be visible as soon as SetupVR is ready (on Start()).
* _TimeBeforeFirstFadeIn_: The time we should wait before start to fade in once SetupVR is done. Only visible when FadeInOnSetupVRReady is set at true.

![Camera Fade Authoring](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/FadingEffect/CameraFadeAuthoringParameters.png)

### Call Fading effect from code
You can use this feature from within your code by calling one of those two events:

* **[StartFadingOutEvent](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Events/StartFadingOutEvent.cs)**: This will launch a Fading Out effect (Transparent to Black). Two parameters are available:
1. You can chose if, after the fade out is done, we should automatically start to fade in. Its base value is set to true, you only need to change the shouldFadeInWhenDone to false if you want a simple fade out (upon loading a new scene with a new SetupVR and CameraFader in it for example).
2. You can override the fading speed specify in the editor by changing the default value of speedOverride in the event parameters. This value will be given as well to the next StartFadingInEvent if shouldFadeInWhenDone is set at true.

```c#
private void CallFadingOut() 
{
    // This next line call a Fading Out Effect that will automatically start a new Fade In effect when done. It as well keeps the value specified in the CameraFadeAuthoring
    new StartFadingOutEvent();
    // This next line call a Fading Out Effect, but the screen will stay black when done (no automatic fade in). It as well override the fading speed specified in the CameraFadeAuthoring
    new StartFadingInEvent(false, 2.0f);
}
```

* **[StartFadingInEvent](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Events/StartFadingInEvent.cs)**: This will launch a Fading In effect (Black to Transparent). You can override the fading speed specify in the editor by changing the default value of speedOverride in the event parameters.

```c#
private void CallFadingIn() 
{
    // This next line call a Fading In Effect and keep the value specified in the CameraFadeAuthoring
    new StartFadingInEvent();
    // This next line call a Fading In Effect while overriding the fading speed specified in the CameraFadeAuthoring
    new StartFadingInEvent(2.0f);
}
```

### Check when the Fading effect is done
You may want to perform some action when one of the Fading effect is done (for example: Teleport a user to some place else once the Fading Out is done, and before Fading In start). To do this, two events are at your disposal for you to listen to:

* **[OnFadingOutEndedEvent](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Events/OnFadingOutEndedEvent.cs)**: This event is raised as soon as the Fading Out event is done, and the user's screen is completely black. Here's how to listen to it and perform whatever you want:

```c#
private void Awake() 
{
    // Registration of your callback 
    OnFadingOutEndedEvent.Listeners += YourCallbackMethod;
}

private void OnDestroy() 
{
    // Unregistration of your callback
    OnFadingOutEndedEvent.Listeners -= YourCallbackMethod;
}

private void YourCallbackMethod(OnFadingOutEndedEvent _) 
{
    // your code here for when the Fade Out effect is done
}
```

* **[OnFadingInEndedEvent](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Events/OnFadingInEndedEvent.cs)**: As for the OnFadingOutEndedEvent, this event is raised as soon as the Fading In event is done, and the user's screen is completely visible. Here's how to listen to it and perform whatever you want:

```c#
private void Awake() 
{
    // Registration of your callback 
    OnFadingInEndedEvent.Listeners += YourCallbackMethod;
}

private void OnDestroy() 
{
    // Unregistration of your callback
    OnFadingInEndedEvent.Listeners -= YourCallbackMethod;
}

private void YourCallbackMethod(OnFadingInEndedEvent_) 
{
    // your code here for when the Fade Out effect is done
}
```


## How it works 
The [CameraFadeAuthoring](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Components/CameraFadeAuthoring.cs) script is creating a new entity based on the PlanePrefab provided in the parameter. As this prefab has a MeshRenderer, the entity will as well have a MeshRenderer component provided by the Hybrid Renderer package (that's actually the only reason we need this package in VRSF). 

This entity will always be placed in front of the User's eyes (Camera) thanks to the [CameraFadeTransformationSystem](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Systems/CameraFadeTransformationSystem.cs). This system as a reference to the VRSF_Components.VRCamera (or to the MainCamera if VRSF_Components.VRCamera is null) and place the plane 0.3 meter in front of it.

The [CameraFadeInSystem](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Systems/CameraFadeInSystem.cs) and [CameraFadeOutSystem](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Systems/CameraFadeOutSystem.cs) are taking care of adding the required Components to the entity so the [CameraFadeSystem](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Systems/CameraFadeSystem.cs) can modify the alpha of the plane's material accordingly. When one of the StartFading event is raise, those sytems either add a [CameraFadeIn](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Components/CameraFadeIn.cs) or a [CameraFadeOut](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Components/CameraFadeOut.cs) component (which are basically tags) to the entity.

The CameraFadeSystem listen to those event as well to set the alpha of the plane to 1.0f (opaque) or 0.0f (transparent) respectively for the CameraFadeIn and the CameraFadeOut Events.

One frame later, in the OnUpdate method, as we have now an entity containing the CameraFadeIn or CameraFadeOut component, the CameraFadeSystem can run and set the alpha going up or down accordingly.

The last system used is the [CameraFadeOnSetupVRReadySystem](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/FadingEffect/Systems/CameraFadeOnSetupVRReadySystem.cs). This one is only used when the FadeInOnSetupVRReady is set to true in the editor. It calculates since when SetupVR is ready, and raise the StartFadingInEvent when the timer is above the time specified in TimeBeforeFirstFadeIn.



# Hand Movements
## What is that ?
This script is one of the only one that wasn't refactored to ECS, for ease-of-use purposes. 

![Add Hand Velocity detector](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/HandMovements/AddComponent.png)

It provides a basic code to detect the Velocity and Angular Velocity of the user's controllers. 

## How to use 
Simply place the HandVelocityDetector component on whichever object you desire, it doesn't matter. 

![Hand Velocity Detector](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Wiki_Resources/CorePackage/HandMovements/HandVelocityDetectorParameters.png)

Chose the hand you want to check using the provided boolean (Is Left Hand). You can then access two public variables by referencing the script, HandVelocity and HandAngularVelocity.

## How it works 
We use the XRNodes Library provided by Unity to check the Velocity and Angular Velocity of the nodes.



# Haptic
## What is that ?
Haptic feature is the possibility to make one of the controller vibrate. It's a basic, often used feature in games which give a feedback to the user when he's doing an action. 

It is use in VRSF in the UI Package, when the user interact with a UI element and will as well be use in a [later update of the Curve Teleporter](https://github.com/Jamy4000/VRSF_DOTS/issues/37).

## How to use 
If you want to provoke a simple Haptic feedback to the user, you can either use:
* The event provided by VRSF. You first chose the Hand receiving the feedback, and can then adapt the Amplitude and Duration of the feedback based on optional parameters:
1. EHand: The controller receiving the feedback.
2. Amplitude: How strong the haptic feedback should be. Only tested on Oculus devices. You can either set it via a float value, or use one of the provided EHapticAmplitude enumerator (VRSF.Core.Haptic.EHapticAmplitude).
3. Duration: How long should the Haptic feedback take place. You can either set it via a float value corresponding to the time in seconds, or use one of the provided EHapticDuration enumerator (VRSF.Core.Haptic.EHapticAmplitude).

```c#
private void RaiseNewHapticFeedback() 
{
    // This provoke a small Haptic feedback in the right hand, lasting 1 second
    new OnHapticRequestedEvent(EHand.RIGHT, EHapticDuration.MEDIUM, EHapticAmplitude.LIGHT);

    // This provoke a strong Haptic feedback in the left hand, lasting 0.1 second
    new OnHapticRequestedEvent(EHand.RIGHT, 0.1f, 1.0f);
}
```

* The Native Unity, using XRNodes. Only copy paste those line and adapt your parameters accordingly:

```c#
private void RaiseNewHapticFeedback() 
{
    // This provoke a small Haptic feedback in the right hand, lasting 1 second
    InputDevices.GetDeviceAtXRNode(XRNode.RightHand).SendHapticImpulse(0, 0.1f, 1.0f);

    // This provoke a strong Haptic feedback in the left hand, lasting 0.1 second
    InputDevices.GetDeviceAtXRNode(XRNode.LeftHand).SendHapticImpulse(0, 1.0f, 0.1f);
}
```


## How it works 
We use the XRNodes Library provided by Unity to send a Haptic Impulse to one of the controller. It use a ComponentSystem, but doesn't Update itself as there's no entities to work on.



# Raycasting
## What is that ?
VRSF integrate a native Raycasting System for VR. This calculate rays and raycast hits coming from 3 custom positions:
* The Camera: this correspond to VRSF_Component.VRCamera, which is one of the deep child of SetupVR. You can still use this system though, as it looks for a GameObject with tag "MainCamera" when VRSF_Component.VRCamera is null.
* The Left Controller: this correspond to VRSF_Component.LeftController, which is one of the deep child of SetupVR.
* The Right Controller: this correspond to VRSF_Component.RightController, which is one of the deep child of SetupVR.

This feature let you use features like VR UI, Object Hovered events, or click with a controller on something.

## How to use 
To create a VRRaycast entity, you need to place a VRRaycastAuthoring in your scene (either by adding the component to a gameObject, or by Right Clicking in the hierarchy > VRSF > Raycast, Laser and VR Clicker > Add Basic Raycaster). 

This script will take care of creating a new entity and adding to it all components that are required by the VRSF's Raycasting Systems. 

To access the Raycast Systems results, three options are left to you:

1. **Create new Systems**: If you want to code using DOTS, you can create new Systems that filter entities which contains one of the following IComponentData:
* _VRRaycastParameters_: Give you access to variable that were set in Editor and that shouldn't change (excluded Layers, max Raycast distance, ...)
* _VRRaycastOrigin_: Just to know from where this entity is starting it's Raycasting.
* _VRRaycastOutputs_: The actual output of the calculations, with a Ray and a RaycastHit variable.

2. **Use the provided events**: When the UseHoverFeature checkbox is set at true in the VRRaycastAuthoring Inspector, you can listen to the following events to know whenever something is being hovered with a Raycast. 

```c#
private void Awake() 
{
    // Registration of your callback 
    OnStartHoveringObject.Listeners += DoSomethingOnStartHovering;
    OnObjectIsBeingHovered.Listeners += DoSomethingOnIsHovering;
    OnStopHoveringObject.Listeners += DoSomethingOnStopHovering;
}

private void OnDestroy() 
{
    // Unregistration of your callback
    OnStartHoveringObject.Listeners -= DoSomethingOnStartHovering;
    OnObjectIsBeingHovered.Listeners -= DoSomethingOnIsHovering;
    OnStopHoveringObject.Listeners -= DoSomethingOnStopHovering;
}

private void DoSomethingOnStartHovering(OnStartHoveringObject info)
{
    Debug.LogFormat("We just started Hovering something. Ray Origin was {0} and the object is {1}.", info.RaycastOrigin, info.HoveredObject);
}

private void DoSomethingOnIsHovering(OnObjectIsBeingHovered info)
{
    Debug.LogFormat("Something is being hovered right now. Ray Origin was {0} and the object is {1}.", info.RaycastOrigin, info.HoveredObject);
}

private void DoSomethingOnStopHovering(OnStopHoveringObject info)
{
   Debug.LogFormat("Something was being hovered and isn't anymore. Ray Origin was {0} and the object was {1}.", info.RaycastOrigin, info.UnhoveredObject);
}
```

3. **Access static variables**: For ease of use, we set the currently hovered object as static variables in the [InteractionVariableContainer](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/VRInteractions/Static_Class/InteractionVariableContainer.cs), and provide a boolean as well to check if something is currently being Hovered. 

_Warning_: You can as well only use those variables if the UseHoverFeature is set at true in the Inspector.

For more info about how to "click" on objects, please check the [VR Clicker Section below](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#vr-interactions).


## How it works 
The VR Raycast sytems is using three main Components, listed above : VRRaycastParameters, VRRaycastOrigin and VRRaycastOutputs.

The **VRRayCalculationsSystem** is calculating the Rays for VR. If the Device Loaded isn't the Simulator, this system is running every frame and store the calculated Rays in the Ray variable of the VRRaycastOutputs.

On the other side, the **SimulatorRayCalculationsSystem** is only used for when we use a Simulator. If the VRRaycastOrigin has an origin of LEFT_HAND or RIGHT_HAND, we check the position of the mouse on the screen. If the origin is the CAMERA, we use a forward vector from the MainCamera.

The **RaycastHitCalculationsSystem** is calculating, based on the rays provided in the two other systems, the hits that can be generated. The result are as well stored in the VRRaycastOutputs, in [the RaycastHitVariable](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/Raycasting/Components/RaycastHitVariable.cs) (custom struct created for VRSF).

Finally, if we use a Hover feature, the **VRHoveringSystem** is then running and will raise the three events presented above, with the corresponding parameters.



# VR Clicker
## What is that ?
This feature is here to let you click on 3D and 2D objects in VR without having to write a single line of code. The System work alongside the VR Raycast System, and, in case you want to click using a Raycast coming out of the controllers, it's highly recommended to let a LaserPointerAuthoring as well on the same GameObject.

**IMPORTANT** You need a VR Clicker to be able to use the VR UI Package, and more precisely to be able to click on all VR UI Elements.

**IMPORTANT 2** All objects that can be clicked requires a Collider (trigger or not), for the RaycastHit Systems to detect them !


## How to use 
### Setup the VR Clicker
You can Instantiate a new VR Clicker by Right Clicking in the Hierarchy > VRSF > Raycast, Laser and VR Clicker > Add Raycaster with VR Clicker (or Add Raycaster with Laser and VR Clicker). You then need to set the parameters for the VRRaycastAuthoring and the VRInteractionsAuthoring. 

I strongly suggest to use the Trigger button as ButtonToUse in the VRInteractionsAuthoring script, as it's the most common one used in VR. If you use the SimulatorButtonProxy provided in the alongside the VRClicker, I would also suggest to use the Left Mouse Click (set by default).

A couple of things are optional on this prefab:
* _SimulatorButtonProxyAuthoring_: as explained in the [VR Simulator Section](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#setup-a-simulator-button-proxy), this is not mandatory, it's just to help you test your app without having to struggle with putting your headset on. 
* _LaserPointerAuthoring_: This component will display a Laser Pointer using a LineRenderer. You may remove this component and the LineRenderer next to it, but it's still advised to let it if you want to cast a Raycast from the Controllers and give a visual feedback to your users. [See the Section below for more info](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#laser-pointer). 


### Fetch clicked objects
This feature work in the same way as [the Hovering feature we were writing about just above](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#raycasting); there's 3 methods to get the currently clicked object:

1. **Create new Systems**: If you want to code using DOTS, you can create new Systems that filter entities which contains a _VRClicker_ component. This will give you access to the button we're using for click check, from which hand we're waiting for the Input, and if the user can click right now. The entity is working with the Raycast System, so you can as well fetch all IComponentData listed [in the section above](https://github.com/Jamy4000/VRSF_DOTS/wiki/Core-Package#how-to-use-7).

2. **Use the provided events**: Every time the user is interacting correctly with the 'clicking' button (interaction provided in the VRInteractionsAuthoring), a set of three events are raised one after the other. Here's how to use them:

```c#
private void Awake() 
{
    // Registration of your callback 
    OnVRClickerStartClicking.Listeners += DoSomethingOnStartClicking;
    OnVRClickerIsClicking.Listeners += DoSomethingOnIsClicking;
    OnVRClickerStopClicking.Listeners += DoSomethingOnStopClicking;
}

private void OnDestroy() 
{
    // Unregistration of your callback
    OnVRClickerStartClicking.Listeners -= DoSomethingOnStartClicking;
    OnVRClickerIsClicking.Listeners -= DoSomethingOnIsClicking;
    OnVRClickerStopClicking.Listeners -= DoSomethingOnStopClicking;
}

private void DoSomethingOnStartClicking(OnVRClickerStartClicking info)
{
    Debug.LogFormat("We just started Clicking on something. Ray Origin was {0} and the object is {1}.", info.RaycastOrigin, info.ClickedObject);
}

private void DoSomethingOnIsClicking(OnVRClickerIsClicking info)
{
    Debug.LogFormat("Something is being clicked right now. Ray Origin was {0} and the object is {1}.", info.RaycastOrigin, info.ClickedObject);
}

private void DoSomethingOnStopClicking(OnVRClickerStopClicking info)
{
   Debug.LogFormat("Something was being clicked and isn't anymore. Ray Origin was {0} and the object was {1}.", info.RaycastOrigin, info.UnclickedObject);
}
```

3. **Access static variables**: For ease of use, we set the currently clicked object as static variables in the [InteractionVariableContainer](https://github.com/Jamy4000/VRSF_DOTS/blob/master/VRSF_DOTS/Assets/VRSF/Core/Scripts/VRInteractions/Static_Class/InteractionVariableContainer.cs), and provide a boolean as well to check if something is currently being clicked. 


## How it works 
The VR Clicker Sytems is basically a layer build on top of the VRRaycast System, the VR Inputs System and the VR Interactions Systems. It works kind of like the CBRA System, but using raycast to check which object is clicked.

The [VRClickerAuthoring script](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/VRClicker/Authoring/VRClickerAuthoring.cs) has a unique method, _AddPointerClickComponents_, called from the VRRaycastAuthoring. This method takes the entity created in the VRRaycastAuthoring script and add the VRClicker component on it, as well as the VR Interactions components using the [InteractionSetupHelper.SetupInteractions](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/VRInteractions/Static_Class/InteractionSetupHelper.cs) method.

Once everything is setup correctly, the VRClicker Systems can start running: 
1. **VRClickerStartClickingSystem**: This system wait until a _StartClickingEventComp_ is added to the VRClicker Entity (from the Input Systems). When it's the case, the system is activated and check which object is currently being hit. It then raise the _OnVRClickerStartClicking_ event accordingly (raised as well when nothing is hit).
2. **VRClickerIsClickingSystem**: This system is running as long as there's no _StartClickingEventComp_ or _StopClickingEventComp_ on the VRClicker Entity. When it's the case, the system is activated and check if the VRClicker is currently clicking (VRClicker.IsClicking, set in VRClickerStartClickingSystem and VRClickerStopClickingSystem). If the user is indeed clicking, we raise the _OnVRClickerIsClicking_ event (raised as well when nothing is hit).
3. **VRClickerStopClickingSystem**: This system wait until a _StopClickingEventComp_ is added to the VRClicker Entity (from the Input Systems). When it's the case, the system is activated and simply raise the _OnVRClickerStopClicking_ event using the currently cached object in the [InteractionVariableContainer](https://github.com/Jamy4000/VRSF_DOTS/blob/develop/VRSF_DOTS/Assets/VRSF/Core/Scripts/VRInteractions/Static_Class/InteractionVariableContainer.cs) script.


**WARNING** The value of the ClickedObject in _OnVRClickerStartClicking_ and _OnVRClickerIsClicking_, as well as the UnclickedObject in _OnVRClickerStopClicking_ events, will always be the same : If the user clicked on a cube first, and then move its laser around, pointing at something else, you will still get the cube as the currently clicked object.



# Laser Pointer
## What is that ?
The Laser Pointer is a feature often used in VR: It creates a Laser that starts from the one of the controller, and help you point at something (like UI Elements for example). 

When using the VR Clicker feature for controllers, it's strongly recommended to add a Laser Pointer to help the user see what he's pointing at.

## How to use 
To place a Laser Pointer in the scene, Right Click in the Hierarchy > VRSF > Raycast, Laser and VR Clicker > Add Raycaster with Laser Pointer (or Add Raycaster with Laser and VR Clicker). 

You then have to set the parameters in the VRRaycastAuthoring script and the LaserPointerAuthoring script, and you're good to go !

The laser is slowly disappearing by default when not hitting anything (or when hitting object that are placed in the Excluded Layers of the VRRaycastAuthoring Inspector). If you want to disable this, simply bring the **Disappearance Speed** parameter to 0.

## How it works  
The VRRaycastAuthoring wil call the _AddLaserPointerComponents_ method from the LaserPointerAuthoring, which will add the different required components to the entity provided in the parameters of the method. Here's a list of those Components:
* _LaserPointerState_: Handle the actual state of the laser pointer.
* _LaserPointerLength_: Contains the mandatory variables to calculate the length of the laser, as well as its end position.
* _LaserPointerVisibility_: Used to calculate the disappearance speed of the laser. If the Disappearance Speed is set to 0 or less, this component won't be added, and the LaserPointerVisibilitySystem won't run.

The _LaserPointerLengthSystem_, _LaserPointerVisibilitySystem_ and _LaserPointerStateSystem_ scripts are then running to keep the LineRenderer updated on which EndPoint it should reach, if it should be displayed or not, and, if set correctly, at which speed is the laser disappearing.

To connect the Entities Systems to our LineRenderer, we need a link between Systems and MonoBehaviors scripts. For that, two scripts are added alongside the LineRender, once the LaserPointerAuthoring is done with its setup: 
* _LaserWidthSetter_: Set the Length (LineRenderer.SetPositions(1, newLength)) of the LineRenderer using an event callback raised within the ECS Systems: OnLaserLengthChanged. Raised within the LaserPointerLengthSystem.
* _LaserLengthSetter_: Set the Width (LineRenderer.startWidth and LineRenderer.endWidth) of the LineRenderer using an event callback raised within the ECS Systems: OnLaserLengthChanged. Raised within the LaserPointerVisibiltySystem.