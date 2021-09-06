# Menu Placement System

This is the user guide to the system. If you are a developer and want to use this system in your application, please also read [the development guide to this system](https://github.com/rwth-acis/VIAProMa/wiki/Menu-Placement-System-Development-Guide).

The menu placement system updates the position, rotation, and scale continuously to ensure that the menus are always within your reach.
It places the menus based on the spatial mapping and your position.
For example, it can prevent the menus from being initialized behind the wall if you are standing in front of it.

## Behavior of Menus
There are two types of menus in this system: the main menu and the object menu. 
Main menus are the menu for the whole application, e.g. the main menu cube.
Object menus are menus for a specific object.

Both of them have also two variants: floating and compact. 
The floating variants are used in capacious environments, while the compact variants are mainly used in narrow environments.

### Behavior of Main Menus
The floating main menu stays in your viewing frustum and moves with you. 
If you are close to a wall, it will be stuck onto it.
If you are in a narrow space, the system will switch it to the compact variant, and place it on your right hand if you are using HoloLens 2 or VR devices or still in your viewing frustum but much closer if you are using HoloLens 1.

### Behavior of Object Menus
The object menu stays between you and the target object that the menu refers to if you are far away from the object.
And it stays beside the menu if you are close to the object.
The exact position is based on your head gaze.
For example, if you are looking at the left side (based on the direction of yourself) of the object, the menu will also be placed on the left side.

Similar to main menus, if the space is not enough, they will be switched to compact variants.
The compact variants can have the same behavior as above, but they can be displayed on your right hand and controller on HoloLens2 and VR devices, respectively, or still in your viewing frustum but much closer on HoloLens 1.
It depends on your position, the spatial mapping, and the distance between you and the target object.

## User Interface
The system also provides a user interface that allows you to do other operations such as manipulating menus.

### System Control Panel
The system control panel is displayed on your right side in your viewing frustum. It has one switch and two buttons. With the switch, you can switch between manual mode and automatic mode. In manual mode, the system does not update the placement of menus. You can open the main menu and close the application with the other two buttons.

[[UserManual/figures/MenuPlacementSystem/MenuController.jpg]]

### App Bar
The app bar is a variant of the original app bar in VIAProMa. The system generates one app bar for each menu if it is enabled by the developers. The app bar provides five functionalities: manipulation, retrieve, switch variant, lock & unlock, and close menus as shown in the figure below from left to right. With these buttons, you can manipulate the menu, retrieve your manipulation, switch between compact and floating variants, make the menu anchor on yourself or on the world coordinate, and close it, respectively. Note you can only perform the switch variant and lock & unlock operation in manual mode.

[[/UserManual/figures/MenuPlacementSystem/ExpandedAppBar.jpg]]
