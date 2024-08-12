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
