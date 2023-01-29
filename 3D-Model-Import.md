# 3D Model Import
With this feature, it is possible for users to download custom 3D models and import them into the scene at runtime. These objects then can be moved and scaled by the user by dragging them across the scene. The system is also capable of multiplayer synchronization for imported models. Finally, 3D models that were imported into a scene can be saved and loaded via the VIAProMa Save/Load system.

## The Model Browser
The core UI element that you can interact with is the Model Browser. It consists of three tabs: the Search Tab, Session Tab and Harddrive Tab. 

Open the Model Browser by tapping the *Import Model* Button in the Main Menu after entering a room:

<img src="https://user-images.githubusercontent.com/34074975/215338279-ed4b10be-fe25-41a6-913f-6dd1b380f089.png" width="20%">

### Search Tab
<img src="https://user-images.githubusercontent.com/34074975/215338721-686805be-cd42-43b2-8c06-2962d058ab33.png" width="30%"><br>

In the Search Tab, it is possible to either enter a URL that directly leads to a **.glb** file located on some server or enter a search term that is then looked up on the 3D asset platform [Sketchfab](https://sketchfab.com/).

<img src="https://user-images.githubusercontent.com/34074975/215338900-bb26a8de-5f1c-4a87-b17d-84203736ef04.png" width="30%">
<img src="https://user-images.githubusercontent.com/34074975/215338963-fc2612e1-8176-4422-95ab-eebe89876dbf.png" width="30%">

When entering a URL, the file is directly downloaded and by clicking *Import* it is spawned into the scene, where it now can be freely moved.<br>
*Note: In order for URLs to be recognized, they must begin with **http://** or **https://** and must end with **.glb**.*

Entering anything else results in a search query being executed, that shows up to four search results at once. By tapping the *Up* and *Down* buttons on the right-hand side, you can scroll through the results one by one. By tapping the *Download* button on a search result, the model will be downloaded. After the download is done, you will see a button to import the model.

### The Session Tab
Inside the Session Tab, you will see all model instances that are currently spawned into the scene. The Session Tab is also synchronized in multiplayer mode, so - as expected - you are able to see the objects everyone else spawned in this room. Additionally, you can highlight models to see which menu entry belongs to which spawned model. This can be helpful, if you imported the same object multiple times. By pressing the *Delete* button, you can remove an object from the scene.

<img src="https://user-images.githubusercontent.com/34074975/215343719-535c8df7-4dc4-48b5-a225-53dfcb0ceb11.png" width="30%">

### The Harddrive Tab
In the Harddrive Tab

## Known Issues


