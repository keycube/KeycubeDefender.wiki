# Importing the KVA Plugin
The KVA plugin is designed to be used in multiple projects as a visual aid for those who are using the keycube. Here is a quick run trough on how to integrate and use it

To start using the KVA plugin, download the KVA folder and add it to the Plugin folder in your project

![image](https://github.com/user-attachments/assets/9143a244-deb6-46b4-badb-8a8955212b51)

![image](https://github.com/user-attachments/assets/07e65f75-8bbc-4e7e-b8de-591c03e54859)


Once it is added, you should see it in the content browser (Engire restart and solution compile/rebuild might be required)

![image](https://github.com/user-attachments/assets/4e3c80da-e80d-4ce7-9d8d-f291824ba77d)

# Using the KVA Plugin
Now that you have access to the plugin, you have access to it's classes and pre-created actors.

## BP_CubeSpawner 
The BP_CubeSpawner will spawn the specified cube at it's location. The specified cube can be changed either using the DefaultCube variable or selected in the option menu later.

To begin, place the BP_CubeSpawner in the scene. The bounds of the outlines are the size of the cube that will be spawned and the arrow is where the keys will be visible from. The arrow should be facing the player or towards where the player is.

![image](https://github.com/user-attachments/assets/ba0c78ec-bd5d-4076-9019-e5498d83b083)

Pressing play will spawn a cube. 

![image](https://github.com/user-attachments/assets/575f3366-a663-499c-b314-29a7915dafaf)

For now, a few things are missing from this cube, like the back lines effect and the keys feedback. We will start by adding the feedback.

## CubeVisual
The cube visual is the object that will be seen in the game. It is what we use to do the feedbacks.

### Feedback
The feedback itself is fairly simple, but you need to bind events to the feedback in order for it to work.

One way to do it is to listen to any key pressed and send it to the cube.
It can be done by using Unreal's "Any Key" node in blueprint and, for ease of access, an event.

In a player controller blueprint, create two event dispatchers with a Key input and call them if the key pressed is a keyboard key

![image](https://github.com/user-attachments/assets/00598583-2d34-4800-a4b0-28ebeab16700)

Add this player controller in a game mode BP and apply it in the world settings

![image](https://github.com/user-attachments/assets/050f6bd4-7d1e-4c1a-8fe9-bddd67615401)

You can now go to, for example, the level blueprint and bind the events for the press and release of the keys to the cube's feedback function

![image](https://github.com/user-attachments/assets/d5993460-540e-470b-88e8-d9cbb7faf625)
![image](https://github.com/user-attachments/assets/e1315b2e-aaf3-4946-9fe8-387bb09b0aa6)
![image](https://github.com/user-attachments/assets/8ff3e1d5-c031-430a-8074-0f7e320aeb0e)

The cube should now give feedback for any key that is pressed. (Do not forget to also bind the event for the releasing of the key to remove the feedback)

![image](https://github.com/user-attachments/assets/f8582e89-1e70-474c-810f-a24495ee0851)

*If you intent to use the keyboard to move as well, do not forget to uncheck "Any Key's" "Consume Input" option.
![image](https://github.com/user-attachments/assets/c5da6c32-dfa7-41fe-8d58-f45126723098)

### Highlighting
The cube also possess a function to highlight keys. It can be used if we want to show the player where to press next, for example.

To highlight keys, we simply need to call the Highlight function. it takes an array of keys into parameter and will highlight them. The last key highlighted will also make the cube rotate according to where it is.

![image](https://github.com/user-attachments/assets/8fddc9fb-bd84-4914-8a72-716fbc48b6dc)
![image](https://github.com/user-attachments/assets/c5ab0bc1-509b-446e-a205-ff07c13b3b45)
![image](https://github.com/user-attachments/assets/e433c53c-141b-49ae-ba10-1b85a3e8fd55)
![image](https://github.com/user-attachments/assets/10e281a6-7ab3-40b6-bee7-64f7c1bea89f)


To unhighlight a key, we do the same with the Unhighlight function.

![image](https://github.com/user-attachments/assets/bf23bf15-ef75-4cb3-996b-2a101f02f946)

## Customization
It is possible to customize the feedback colours by going into the BP_KVA_Keys blueprint and searching for the variables section.

![image](https://github.com/user-attachments/assets/06f4ed61-1f7b-4568-9e8c-1f17cdd83fd4)

# Options
The cube has a few options that can be modified directly in the game. These options are accessible from the WBP_CubeOption widget. It can be added to any menu, but the options might require the cube (or the map) to be reloaded to apply those changes. 

This will add the menu to the viewport : 
![image](https://github.com/user-attachments/assets/18c0e732-2194-4a0f-ad2e-47ac38f38e6e)
![image](https://github.com/user-attachments/assets/2ded43de-f021-4f54-ad86-71857ee5f3c1)

this menu gives access to a few options, like the options to have the cube or not (The cube will be set to invisible) or the option to disable the feedbacks.

One of the major option is the one to change the cube type. For now, there are 2 types of cube which can be selected when pressing the "Change type" button

it will open another level where the cubes are displayed. Clicking on a cube and pressing "confirm" will set this cube as the one to spawn.

![image](https://github.com/user-attachments/assets/726f199a-75e2-4aa5-9116-6dd577a14e4f)

*Changing the return button destination will be required

![image](https://github.com/user-attachments/assets/97517097-a922-4f26-9e9a-4143f87e7a14)

The other major option is the one to change the cube layout.
This is another level where the keys are displayed in front of the camera. Clicking on a key will select it and display the key change prompt.

![image](https://github.com/user-attachments/assets/663603c8-d481-4f1b-b969-f077253f19fe)
![image](https://github.com/user-attachments/assets/2516c567-dbae-463e-819d-138851eb3ac4)


Entering a key that is already present will exchange the two key's position

![image](https://github.com/user-attachments/assets/331959e7-afbc-4efc-acbd-41209be4d919)

Once all the changes are made, pressing the "save" button will save the config to a text file in the content folder

![image](https://github.com/user-attachments/assets/e030439d-8813-406a-ae3c-068b4fd7c27d)

If a layout file is found during the cube spawn, it will load it

![image](https://github.com/user-attachments/assets/337a7e42-7db9-4056-937d-d389359adb08)

It is also possible to change the layout manually in the file. Once a layout is saved, it is written as a text file where every line is a key.

If we are to look at the cube, this is how it would be represented : 

![image](https://github.com/user-attachments/assets/cb9c307c-b08a-4247-a870-4f5a012a0182)

Special keys are written as words (ex : Semicolon)

* This file can be found in game folder -> KeycubeDefender -> Content -> InputLayout.txt

![image](https://github.com/user-attachments/assets/97517097-a922-4f26-9e9a-4143f87e7a14)


