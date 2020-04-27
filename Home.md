# VIAProMA Wiki

Welcome to the VIAProMa wiki!

A Collaborative Mixed Reality Visualization Framework for Immersive Analytics

<p align="center">
    <img src="https://raw.githubusercontent.com/rwth-acis/VIAProMa/master/Frontend/Texture%20Source%20Files/Logo/Logo.png" alt="VIAProMa Logo" height="300" />
</p>

## Table of Contents

 - [Documentation](#documentation)
  * [Features](#features)
- [User Manual](#user-manual)
  * [Prerequisites](#prerequisites)
  * [Project Setup](#project-setup)
  * [Tests](#tests)
  * [Troubleshooting](#troubleshooting)

   
## Documentation
### Features
**Connection Lines**

Connection Lines a feature for the ViaProMa project by Julian Staab, Emilie Hastrup-Kiil and Miriam Kempter supervised by Ralf Klamma and Benedikt Hensen.

**Description:** A tool with which it is possible to connect 3D objects like issues and visualisations using lines. These are customisable in size or color and the feature is integrated into the ViaProMa project. The main purpose of this feature is the visualisation of the dependencies and connections in project development applications.

**How to use this feature:** First you need to enter the Connection Lines menu by clicking the "Connection Lines" button in the Main Menu. To create a line, first press "Enter Line Draw" and then select two issues or visualizations. You can select one of 8 colors and one of two line widths for your line. The object selection can be changed by selecting other objects, thus overwriting the previous selection. Currently selected objects are marked in color. By pressing "Draw Line" the connection line is created. To delete, you can either use "Delete All Lines" to delete all lines or press "Enter Single Delete" to activate the delete mode, which works like creating lines.

**Overview:**

* **connectionlines_WindowAdjustment** - This branch contains the current and latest version of the connection line feature and extends it with a functioning saving logic. In addition, the interface of the feature has been moved to a separate window that is movable via a bounding box and an adjust bar. These additions should be added to the master branch.
* **connectionlines_sharinglogic** - This branch contains the finalized version of the connection line feature from the Mixed Reality Lab 2019/2020. The primary drawing logic as well as the sharing of the lines is implemented.


## User Manual

### Prerequisites

- Recommended [Unity version](https://unity3d.com/de/get-unity/download/archive): 2018.3.14f1
- [Microsoft Mixed Reality Toolkit v2.0.0 RC2.1](https://github.com/microsoft/MixedRealityToolkit-Unity/releases/tag/v2.0.0-RC2.1) (already included in the project)
- [Photon PUN 2](https://assetstore.unity.com/packages/tools/network/pun-2-free-119922) (download through Unity's asset store window in the editor)
- Visual Studio (tested with VS 2017)
- For HoloLens Development:
  - Windows 10 development machine
  - Windows 10 SDK ([10.0.18362.0](https://developer.microsoft.com/de-de/windows/downloads/windows-10-sdk))
  For Android Development:
  - [ARCore SDK](https://github.com/google-ar/arcore-unity-sdk/releases) (tested with ARCore SDK for Unity v1.12.0)
  - Android SDK 7.0 (API Level 24) or later

### Project Setup

1. Install Unity and Visual Studio
2. Clone the project
3. Start Unity, select open and choose the folder Frontend/VIAProMa in the project files
4. Once the project has been loaded, go to Window > Asset Store (or press Ctrl + 9).
Search and download "PUN 2 - FREE" by Exit Games.
To do so, the asset has to be aquired first, then downloaded and then imported.
5. Once PUN has been downloaded, an import window will appear.
Select everything and click on import.
6. After the successful import of the assets, a window should appear which asks for an app ID.
7. Create a free Photon Engine accout under [https://www.photonengine.com/en/pun](https://www.photonengine.com/en/pun).
8. Register a Photon PUN application in order to generate an app ID.
9. Enter the app ID in the dialog window in Unity.
If the window has not appeared or has already been closed, go to Window > Photon Unity Networking > Highlight Server Settings and enter the app ID in the inspector under "Settings/ App Id Realtime".
10. Again, go to the Asset Store and download "Photon Voice 2" by Exit Games.
11. In the import window, select everything that is selectable and click on import.
Some parts of the import are not selectable.
This is fine since they have already been imported with the Photon PUN 2 package.
12. In the the dashboard of the Photon Engine account, create a register a new Photon Voice application and copy its app ID.
13. After the import, go to Window > Photon Unity Networking > Highlight Server Settings and enter the voice app ID under "Settings/ App Id Voice".
14. Open the scene "Main Scene".
A prompt will appear which will ask to import TMP Essentials. Click on the upper button.
15. (Optional) It makes sense to scale the editor icons down.
This can be done under "Gizmos" in the top right of the 3D view.
Pull the top most slider next to "3D Icons" down until the icons in the scene have the right size
16. Run the application once in the editor in order to initialize the collection which keeps track of networked objects.

For Android development, additional steps can be found in ARCore's [quickstart guide](https://developers.google.com/ar/develop/unity/quickstart-android).

### Tests

In addition to the working logic, each of the project's features has been isolated into its own scene which contains a minimal working example for the feature.
This way, the functionality can be tested and new developers can experiment with these features in order to learn how they work.
The scenes are situated in the folder "Tests".

### Troubleshooting

**Problem:** When building the application, errors are shown that the namespace name 'HandJointKind', 'HandMeshObserver' and 'JointPose' are not found.

**Solution:** Download the Windows 10 SDK [10.0.18362.0](https://developer.microsoft.com/de-de/windows/downloads/windows-10-sdk).
After that, open the Build Settings Window and change the Target SDK Version and Minimum Platform Version to 10.0.18362.0.

**Problem:** The shared room which was created in one app instance does not appear on the other app instance.
**Solution:** Make sure that both app instances use the same gameVersion which is specified in the launcher script. (Assets/Scripts/Multiplayer/Launcher.cs)
Also ensure that both app instances use the same Photon PUN version.
The PUN version can be seen in the Photon server settings.
Additionally, both instances must have the same Photon app-IDs in the server settings.


