The MoveAround extension of VRDF is a collection of scripts and prefab letting the user move in the scene. Three main features have been developed, with some variants to it:
1. **Flying Mode:** Let you fly in the scene using the Touchpad/Thumbstick on your controller. Can be limited in space (**[WORK IN PROGRESS]** TODO: I think that's actually bugged, do not use this for now) or free of movement, and can as well let you simply slide on the floor (TODO: FEATURE NOT YET IMPLEMENTED).
2. **Teleportation:** Separated in 2 types: Step by Step and Curve Teleporter
3. **Rotation:** Rotate the user by interacting with the Thumbstick/Thumbrest to the right or to the left. Can be a Linear
 rotation or Non-linear rotation.


# Flying Mode
## What is that ?
As its name indicate, this feature let the user fly around in the scene. There's two available mode:
- _Unrestricted Fly:_ The user can fly wherever he want, without limit. This can lead to your user going out of the map, so be careful !
- _**[WORK IN PROGRESS]** Limited Fly:_ you create a Box in your scene (visible when gizmos is on) representing the area where the user is allowed to fly in. This mode is still a work in progress, so there's large chances that it doesn't work (Sorry about that).

**WARNING: This mode can lead to extreme motion sickness with unexperienced users. If you can use something else (like teleportation), I strongly suggest to let the fly option out of your game!**


## How to use 
Like all other VRDF Components, first Right Click in your Scene > VRDF. Then go to Move Around > Fly Mode > With/out Boundaries.

Then simply set type of interaction (click or touch) and the hand using this feature. The button will always be the Thumbstick/Thumbrest, as we need the Y input value of it to check if the user is flying forward or backward. (TODO: Refactor that to let the user chose a button, and the he will only fly forward).

## How it works  



# Linear Rotation
## What is that ?

## How to use 

## How it works  


# Non Linear Rotation
## What is that ?

## How to use 

## How it works  


# Step by Step Teleportation
## What is that ?

## How to use 

## How it works


# Curve Teleporter
## What is that ?

## How to use 

## How it works    