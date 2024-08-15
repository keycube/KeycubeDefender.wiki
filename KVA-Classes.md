KVA (Keycube Visual Aid) is an Unreal engine plugin that adds a visual aid for the Keycube.

# Keys
This is the class for each individual keys on the cube. Each keys handle their own state (pressed, highlight, normal).

### KeyPressed_Keys()
Gives the visual feedback of the key being pressed and gives it the pressed state <br>
It overrides the highlight state

### KeyReleased_Keys()
Gives the visual feedback of the key being released and removes the pressed state from it<br>
If the highlight state is still present, it will highlight it back

### HighlightKey()
Gives the visual feedback of the key being highlighted and gives it the highlight state<br>
The feedback will not be visible if the key is pressed, but the state will still be applied

### KeyReleased_Keys()
Gives the visual feedback of the key being unhighlighted and removes the highlight state from it<br>
If the key is pressed when this function is called, it will only remove the highlighted state

### ChangeKey(FKey NewKey)
Changes the key's associated input and updates the visual associated with it by getting the FName of the key<br>
If the key is declared as "None", the same will be done, but the visual will be replaced by an empty string

# CubeVisual
This is the core of the plugin. It is the visual representation of the cube, which handles the game events and tells the keys to trigger their feedback

### KeyPressed(FKey KeyToPress) / KeyReleased(FKey KeyToRelease)
If the specified key is present on the cube and the option to display the feedback is on, makes the key call it's visual feedback of being pressed / released

### HighlightKeys(TArray<FKey> keysToHighlight) / UnhighlightKeys(TArray<FKey> keysToHighlight)
For each of the specified keys, if the specified key is present on the cube and the option to highlight keys is on, makes the key call it's visual feedback of being highlighted / unhighlighted.
Also make the cube rotate to better display the key if the option to rotate it is on.

### FillKeyMatrix(TArray<UChildActorComponent*> KeyActors, int Row, int Face)
Fills a map of the keys (by face and rows).
This is used in the blueprint to specify which key object is where on the cube. It is used to load the key layout later.

![image](https://github.com/user-attachments/assets/cc4fb736-b1b3-4f9b-8daf-e09e9b88f3aa)

### SaveKeyMatrix()
Saves the keys within the matrix to a text file, allowing the share and the loading of a custom key layout. The keys are saved line by line and faces by faces, so the 16 first letters will be on the face 0 and the 16 others will be on the face 1<br>

![image](https://github.com/user-attachments/assets/cb9c307c-b08a-4247-a870-4f5a012a0182)

The saved matrix can be found in the game folder -> KeycubeDefender -> Content -> InputLayout.txt <br>

* How to change those keys and use the file is explained in the KVA tutorial section

### ChangeKey(AKVA_Keys* ChangingKey, FKey NewKey)
Changes the specified key to another one. If the new key is already present, we make them exchange positions

### GetKey(int Face, int Row, int Column)
Returns the key at the specified position in the matrix

### FillKeyMap()
Fill the map of association between the inputs and the keys on the cube

### LoadKeyMatrix()
If a saved input file is present, loads the key matrix specified in it. If there is no saved matrix, the default cube layout will stay

### RotateCube(FKey KeyToFace)
Sets the cube to rotate to better show the specified key. It uses the direction of the key compared to the center of the cube. The rotation can also be affected by the rotation options and by the rotation specified in the cube's variables

# CubeSpawner
The cube spawner is used to spawn the right type of cube specified in the settings.

### FetchCubeType()
Goes in the saved options to fetch the type of cube selected. If no cube has been set in the settings, the default one (specified in the cube's variables) will be returned

### ChangeCubeType()
Spawns the cube type that was fetched in the **FetchCubeType()** function

# Cube_SaveType
Unreal save system containing the blueprint of the desired cube type

# SaveCubeOption
Unreal save system containing the cube's options (show the cube, if it should rotate, if the rotation is inverted, if we should see the next key highlighted, if the current key should be highlighted...)












