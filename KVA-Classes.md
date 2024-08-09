KVA (Keycube Visual Aid) is an Unreal engine plugin that adds a visual aid for the Keycube.

# Keys
This is the class for each individual keys on the cube. Each keys handle their own state (pressed, highlight, normal).

### KeyPressed_Keys()
Gives the visual feedback of the key being pressed and gives it the pressed state

### KeyReleased_Keys()
Gives the visual feedback of the key being released and removes the pressed state from it

### HighlightKey()
Gives the visual feedback of the key being highlighted and gives it the highlight state

### KeyReleased_Keys()
Gives the visual feedback of the key being unhighlighted and removes the highlight state from it

### ChangeKey(FKey NewKey)
Changes the key's associated input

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

### SaveKeyMatrix()
Saves the keys within the matrix to a text file, allowing the share and the loading of a custom key layout.

### ChangeKey(AKVA_Keys* ChangingKey, FKey NewKey)
Changes the specified key to another one. If the new key is already present, we make them exchange positions

### GetKey(int Face, int Row, int Column)
Returns the key at the specified position in the matrix

### FillKeyMap()
Fill the map of association between the inputs and the keys on the cube

### LoadKeyMatrix()
If a saved input file is present, loads the key matrix specified in it

### RotateCube(FKey KeyToFace)
Sets the cube to rotate to better show the specified key

# CubeSpawner
The cube spawner is used to spawn the right type of cube specified in the settings.

### FetchCubeType()
Goes in the saved options to fetch the type of cube selected.

### ChangeCubeType()
Spawns the cube type that was fetched in the **FetchCubeType()** function

# Cube_SaveType
Unreal save system containing the blueprint of the desired cube type

# SaveCubeOption
Unreal save system containing the cube's options (show the cube, if it should rotate, if the rotation is inverted, if we should see the next key highlighted, if the current key should be highlighted...)












