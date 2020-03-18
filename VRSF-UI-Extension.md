The UI Extension package from VRSF is basically the same as the one from Unity, but with a support for VR and some more small features. This is one of the only part from VRSF which do not use DOTS directly, as all our UI classes extends the basic UnityEngine.UI classes (Button, Slider, Dropdown, ...).

You can use all those features as you would with the basic 2D UI Elements from Unity: You can for example create a VR Scrollview and add a VerticalLayoutGroup to display images, or make an Interactable Wristband with animations to open a menu on top of the user's controller, ...

There's 3 simple requirements to be able to use this extension:
1. **You need to attach a Collider to those scripts.** By default, we use a BoxCollider, but a 2DBoxCollider, a sphere or even a capsule Collider would work !
2. **You absolutely need a VRRaycastAuthoring script to create a Raycaster Entity.** The authoring script can be place in an another, additive scene, but without one, you won't e able to interact with the VRSF UI. If you try to place a VRSF UI Element in a scene where there's no VRRaycastAuthoring script, an error will be shown in your console.
3. **The parent Canvas needs to be in World Space.** This is no VRSF requirement, but more of a Unity requirement: Canvas with Render Mode set to something else than World Space won't be seen in VR. If you want to show a UI right in front of the User's eyes (can be a bit weird though), place a World Space canvas in front of the VRCamera object.


# Shared Parameters
Most of the interactable VRSF UI Elements have a couple of shared parameters, here's there descriptions:
* _Controller Clickable_: This option let you click on the UI Elements using the controllers (or whichever model you want). To use this feature, you going to need a couple of things:
1. **Set the Tag of the GameObject used to click on the UI Elements to "UIClicker" or "ControllerBody".** This is done by default if you're using the basic controllers from VRSF (Right Click in Hierarchy > VRSF > Controllers); 
2. **Be sure that the GameObject used to click has a RigidBody attached to it.** This is as well already setup if you use the basic VRSF Controllers.
3. **Add a Collider to the GameObject used to click.** As before, this is done on the basic VRSF Controllers.

If you need to try this feature, just use the basic VRSF Controllers, and you should be good to go.

* _Set Collider Auto_: This option will automatically setup the size and center of your BoxCollider on Start. This only work if your VRSF UI Element is placed on a RectTransform, and if you use a BoxCollider.



# VR Button
## What is that ?
A VR Button is the VRSF version of Unity's UI Button. It can be use as a normal, Unity-like UI element, but it has another big advantage: **You can place it on whichever GameObject you want**, as long as there's a Collider attached to it. 

You can for example use this script to create a Big Red Button for the user to press on, or make a lever to open a door.

## How to use 
There's two ways to add a VRButton to your scene:
1. _Use the VRSF Editor Script:_ Inside a Canvas, Right click in the hierarchy on the GameObject where you want to add your button > VRSF > UI > VR Button.
2. _Add the component on a GameObject:_ On a GameObject that has a Collider attached to it, simply click on Add Component > VRButton.

Once the VRButton component is placed on your GameObject, you can use it as a normal Button as you would do in Unity.

On top of that, two UnityEvents have been added for ease-of-use:
* _OnHover:_ Raised when the Button is Hovered by the VR Raycaster.
* _OnStopHovering:_ Raised when the user stopped hovering the button.

**WARNING** Those two event will only be available if your VRRaycastAuthoring script has the _UseHoverFeature_ toggle set at true.


## How it works  
The VRButton Script extends the basic Button for Unity, to have the same exact features. It integrates a Custom Editor script to display new events and the VRSF Parameters.

// TODO write the rest


# VR Dropdown
## What is that ?

## How to use 

## How it works  


# VR InputField
## What is that ?

## How to use 

## How it works  


# VR Keyboard
## What is that ?

## How to use 

## How it works


# VR Scrollbar
## What is that ?

## How to use 

## How it works    


# VR ScrollRect
## What is that ?

## How to use 

## How it works  


# VR AutofillSlider
## What is that ?

## How to use 

## How it works  


# VR HandleSlider
## What is that ?

## How to use 

## How it works  


# VR Toggle
## What is that ?

## How to use 

## How it works  