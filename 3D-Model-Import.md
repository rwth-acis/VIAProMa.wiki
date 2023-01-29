# 3D Model Import
With this feature, it is possible for users to download custom 3D models and import them into the scene at runtime. These objects then can be moved and scaled by the user by dragging them across the scene. The system is also capable of multiplayer synchronization for imported models. Finally, 3D models that were imported into a scene can be saved and loaded via the VIAProMa Save/Load system.

## The Model Browser
The core UI element that you can interact with is the Model Browser. It consists of three tabs: the Search Tab, Session Tab and Harddrive Tab. 

Open the Model Browser by tapping the *Import Model* Button in the Main Menu after entering a room:

<img src="https://user-images.githubusercontent.com/34074975/215338279-ed4b10be-fe25-41a6-913f-6dd1b380f089.png" width="20%">

### Search Tab
<img src="https://user-images.githubusercontent.com/34074975/215338721-686805be-cd42-43b2-8c06-2962d058ab33.png" width="30%"><br>

In the Search Tab, it is possible to either enter a URL that directly leads to a **.glb** file located on some server or enter a search term that is then looked up on the 3D asset platform [Sketchfab](https://sketchfab.com/).

<img src="https://user-images.githubusercontent.com/34074975/215338900-bb26a8de-5f1c-4a87-b17d-84203736ef04.png" width="40%">
<img src="https://user-images.githubusercontent.com/34074975/215338963-fc2612e1-8176-4422-95ab-eebe89876dbf.png" width="40%">

When entering a URL, the file is directly downloaded and by clicking *Import* it is spawned into the scene, where it now can be freely moved.<br>
***Note:** In order for URLs to be recognized, they must begin with **http://** or **https://** and must end with **.glb**. It is not possible to download any other 3D model files other than **.glb** files. Fortunately, Sketchfab has a **.glb** file for every model on their website, and popular 3D modeling applications like Blender allow for the export of **.glb** files.*

Entering anything else results in a search query being executed, that shows up to four search results at once. By tapping the *Up* and *Down* buttons on the right-hand side, you can scroll through the results one by one. By tapping the *Download* button on a search result, the model will be downloaded. After the download is done, you will see a button to import the model.

### The Session Tab
Inside the Session Tab, you will see all model instances that are currently spawned into the scene. The Session Tab is also synchronized in multiplayer mode, so - as expected - you are able to see the objects everyone else spawned in this room. Additionally, you can highlight models to see which menu entry belongs to which spawned model. This can be helpful, if you imported the same object multiple times. By pressing the *Delete* button, you can remove an object from the scene.

<img src="https://user-images.githubusercontent.com/34074975/215348478-02ae944a-40be-42d3-8df9-ca5e3a26039a.png" width="70%">

### The Harddrive Tab
In the Harddrive Tab, you are able to see all the model files that were downloaded to your local storage. From there, you can also import your downloaded models or delete the model files. When you delete the file of a currently spawned object, it will not disappear. Instead, the *Import* button of this object will become a *Download* button in the Session Browser, so that you can download it from there again.<br>
For example, on the right-hand side, you can see a Session Browser where the file of the second entry was deleted.

<img src="https://user-images.githubusercontent.com/34074975/215349240-e54fe1a2-51bf-4a57-bc4c-0b19e6eac451.png" width="40%">
<img src="https://user-images.githubusercontent.com/34074975/215349869-88a4444f-9329-4730-8953-06bd71575416.png" width="36%">

## Error Handling
- *Download Error*: When a correctly formatted URL is given, but the download fails, the Search Browser will show an error notice.
- *Import Error*: For some **.glb** files, the import module that we use is not able to import these. When this happens, you will see an error item in your Search Browser and, since the file still got downloaded, also an error item in the Harddrive Browser that you can delete.

<img src="https://user-images.githubusercontent.com/96498827/215354972-6446bd0f-090c-474d-8e65-12ef91b67eb0.png" width="40%">
<img src="https://user-images.githubusercontent.com/96498827/215355016-ee550d20-2ce4-4a70-8cc3-a81576519e69.png" width="40%">



## Known Issues
- When you enter a room where someone already spawned multiple models, that you do not have saved on your hard drive, there may occur problems when your client tries to download multiple files at once. There are however ways to prevent this from occurring:
    - Try to communicate with other users which models they are using, to download them beforehand in a private room.
    - Only download new models when everyone who wants to enter the room has already joined the room.
- We encountered an error with the Save system in VIAProMa when we were trying to save something, because the `saveData` directory did not initially exist in the `Backend` directory. You can fix this on your backend server by creating this directory.

