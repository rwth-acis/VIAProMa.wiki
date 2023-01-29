The **Undo-Redo-System** is a tool that can be used to undo and redo various actions. The actions that are currently supported are the following:
* Creating menus
* Positioning, scaling and rotating of objects using the AppBar
* Resizing of the [Kanban Board Columns](https://github.com/rwth-acis/VIAProMa/wiki/Kanban-Board-Column) via the handles
* Resizing of the [Progress Bar](https://github.com/rwth-acis/VIAProMa/wiki/Progress-Bar) via the handles
* Creating objects from the [Visualization Shelf](https://github.com/rwth-acis/VIAProMa/wiki/Visualizations) 
* Moving shelves
* Removing [Visualizations](https://github.com/rwth-acis/VIAProMa/wiki/Visualizations) and shelves


The system can be extended by implementing a command for any function of the project (for developers).

The Undo-Redo-Menu can be accessed in the [Main Menu](https://github.com/rwth-acis/VIAProMa/wiki/Main-Menu).

![Screenshot 2023-01-29 011400](https://user-images.githubusercontent.com/115874402/215344963-39b861b0-8fe7-4aa8-b62b-426068151c03.png)


By pressing the “Follow Me” button, the button following the player can be toggled on or off. For undoing and redoing actions you can press the “Undo” and “Redo” buttons which will indicate by their grey color if there is no action to be undone or redone.

![Untitled](https://user-images.githubusercontent.com/115874402/215344936-a6a14a9f-f183-44c1-8039-624614ab00c0.png)

The “History” button opens a new menu - the Undo-History menu. This menu displays the history of the actions that have been executed through which can be scrolled via the “Up” and “Down” buttons. In order to follow where the current state is, the correspondent action is changed to a blue color. Additionally, by pressing the square buttons on the left side of the menu the associated state is restored. Just like the Undo-Redo-Menu, the “Follow Me” behavior can be toggled. 

![image](https://user-images.githubusercontent.com/115874402/215345145-72bd3612-4df0-4f72-8efe-435382d4b0b9.png)