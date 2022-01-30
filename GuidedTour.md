# Configuration Files

## GuidedTour.json

The configuration file for the GuidedTour system can be found at `Assets/GuidedTour/Configuration/GuidedTour.json`.
The json file contains an array called `sections` where every section contains a `sectionName` and an array of `tasks`.
Every task contains the following attributes
- `id` Links the task to its corresponding instance in the `GuidedTour.unity` scene. This option is not requiered, if it is not present, a `SimpleTourTask` will be created automatically.
- `name` The name / title of the task. This attribute references a translation in the lanuage file
- `description` The description of the task. As `name` this also references a translation.
- `action` The action which is wanted by the user or if it is a `SimpleTourTask` the label on the continue button.

## Languages.json

The langugae file is located at `Assets/GuidedTour/Configuration/Languages.json`. It contains a `defaultLanguage` and an array of `entries`. Each entry has a `name` which follows the syntax `identifier:language` and a translation attribute which is the string for this identifier and language.




# Creating new Tasks

TODO ___________  Hinzufügen wie man einen Task in den config files erstellt.

## InteractableTourTask.cs

This task requires the user to interact with the scene by pressing a button.
The script is located at `Assets/GuidedTour/Scripts/TourTasks/InteractableTourTask.cs`.

To set up the task, create an empty GameObject and add this script as a component.
In the inspector you will be able to change the following settings of which the **bold** ones are required:
- `**Id**` Add the Id, you specified for this task in the `GuidedTour.json` file. 
- `**Interactable**` 
- `Highlighter`
- `Is Highlighter Needed`
- `Arrow Position`
- `Indicator Offset`
- `Input Blocker Prefab`
- `Is Input Blocker Needed`
- `Input Blocker Offset`
- `Input Blocker Scale`

## KeyboardTourTask.cs