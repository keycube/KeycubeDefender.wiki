This is a compendium of the game's classes and what they do. For a tutorial on how to use them, please go to the tutorial section

# Letters
The letters are a simple actor with a sprite which the **ships** use to visually represent the words. It also handles the change in it's visuals when the appropriate function is called

### SetSprite()
Gets a sprite from the **GetSpriteFromTable()** function and applies it to the actor’s sprite component.

### GetSpriteFromTable()
Uses the actor’s current letter variable to fetch a sprite from the sprites data table (set in the variables).

### ToHex(FString letter)
Returns the hex code of the letter, making it possible to fetch symbols from the data table.

### SetLetter(FName Letter)
Sets the actor’s current letter variable. Once the letter variable is set, it also updates the sprite.

### Highlight() / Unhighlight() / PrimaryTargetHighlight() / Hide()
Changes the sprite component’s colour to visually show the state of the letter.

# LetterAssociation
Data struct to associate a letter to a sprite. It is used to create the data tables used in the **letter** class.


# Ship
The ships are the enemy in the game. They use a projectile movement to have a constant forward speed, sprites to visually represent if they are targeted and a holder where the letters are going to be attached as child actors.

### Initialize(FString NewWord, int NewWordIndex, float SpeedModifier)
Sets the ship's parameters. Used during the deferred spawn of the actor in the **SpawnShip** function of the **Lane** class.

### SetWord(FString Word)
Sets the word associated to this ship, calls the function to spawn the letters and sets the next letter to be targeted to the 1st one in the list.

### EditDistance()
Distance between what was written and the required word.

### SpawnLetters()
Sets the size of the letters background and spawn them at an equal distance from one another, using the middle of the letter’s holder as a reference point to set the locations. Also registers the letters as child components of the ship.

### Untargeted()
Resets the state of the letters and the target markers. It also resets the word's progression.

### Hit(FName Letter)
Checks if the letter given results in a good or a bad hit. If it results in a good hit, it advances the current letter index (index that tells which letter is next to be hit) to the next one or launches the destroy sequence if it was the last. It also highlights the letter at that new index. Also gives Primary and secondary target feedback.

### ShipDestroyed()
Broadcasts the event for the destruction of this ship (used in other classes) and gives feedback of the ship’s destruction.

### SetShipSpeed(float Modifier)
Sets the speed of the ship (base speed x Modifier).

### SetMainTarget
Applies modifications when this ship becomes the main target (markers appear and the ship is placed on top of the other ones so it is never hidden).
 
# LaneHolder
Actor that spawns and hold the lanes. Also takes care of the ship crashing event.

### SpawnLanes()
Spawns the lanes according to the map width, height and numbers of lanes to spawn specified in the variables.

### FillLanes()
Fill the lane holder's list of lanes.

### OnBoxBeginOverlap(UPrimitiveComponent* OverlappedComp, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)
Handles the overlap event of the end game hitbox and calls the **CityDestroy()** function. Also broadcasts the event of the city's destruction

### OnProximityBeginOverlap(UPrimitiveComponent* OverlappedComp, AActor* OtherActor, UPrimitiveComponent* OtherComp, int32 OtherBodyIndex, bool bFromSweep, const FHitResult& SweepResult)
Handles the overlap event of the proximity hitbox. Once this is triggered, the ship that triggered it will be added to a list. A looping timer will then be triggered if it wasn't already, calling the **UpdateVisualLine** function every 0.2s.

###  UpdateVisualLine()
This function updates the visual representation of the end game line according to the distance between that line and the closest ship in the proximity list. The closer the ship gets, the faster the visual line will blink and the brighter it will get. <br>
The main reason why it is not called in the tick is because it isn't all that useful to call it so often. We also do not need to do a verification or update it every frame if no ships are in proximity. Putting the function in a looping timer allows us to control when it updates.

### ShipDestroy(AKCD_Ship* DestroyedShip)
This function is bound to the destruction event of all the ships in the proximity list. When it is called, it removes that ship from the list. If it was the last one, it stops the update of the visual line and hides it.

### CityDestroy()
Feedback of the city's destruction. Calls the **SpawnExplosion(FVector Location, int OffsetIndex)** function with a delay for better visuals. This function is called a number of time according to the width of the map specified in the variables (one for every 350 units of width). 

### SpawnExplosion(FVector Location, int OffsetIndex)
This function will spawn explosions in pair (since the offset is the same for the two, one is positive and the other is negative) according to the point of origin and an offset on the Y axis.


# Lane
A lane is a point where the ship can spawn. They are dynamically spawned at the beginning of the game from the LaneHolder. Positions and number of those lanes are set in the LaneHolder as well . They also handle the spawning of the ships at their location when the wave manager requires it.

### SpawnShip(TSubclassOf<AKCD_Ship> Ship, int WordIndex, FString Word, float SpeedModifier)
This function is what handles the spawning of the ship. It uses a deferred spawn for the ship blueprint it was fed with and initializes it with the other variables the function received (the word, the index of this word and the speed modifier). Once the ship’s parameters are set, it finishes the ship’s spawning process.
 
# WaveManager
The WaveManager class handles the wave data and the wave itself. It generates the wave data from the current wave number and some simple math for each wave and uses the info to spawn the ships required and with the data they need. It also handles the list of ships alive, a way to get those ships and the handling of the list of available words.

### BeginPlay()
Collects data that will be required during the game like the game mode and the LaneHolder. Also launches the first wave.

### EndPlay()
The EndPlay function has been implemented to stop all timers at the end of the game so events wouldn’t be called after the object’s destruction

### PrepareShip(int ShipTier)
Fetches an available word in the words data table and mark in as unavailable. Once a word is found, we get a random lane from which the ship will be spawned. We then tell this lane to spawn the ship with our data, which returns a reference to the ship that we add to the list of ships alive. We subscribe to the ship’s destruction event and broadcast the ShipSpawn event to notify the other classes. <br>

* If no words is found during this phase, the requested ship will be spawned.

### NextWave()
Advances the current wave index, generates the next wave data and sets up a timer to launch the PlayWaveSequence() in a loop after some time. The timer of the loop will be set to the spawn time of the ships for this wave.

### PlayWaveSequence()
Uses the CurrentWaveData to send which ship is to be spawned to the PrepareShip function. The ship's tier is randomly selected in the possible tiers of the wave, the number of ships to spawn of the tier chosen is then decremented.

### GenerateWaveData(int waveIndex)
Generates data for the requested wave. Data is determined by values from LikelihoodValues for the number of ships and base data + dampener for speed and spawn time

### RemoveShip(AKCD_Ship* Ship)
Removes the ship from the list of ships alive and sets the word it was using as available. Once the last ship has been removed, it calls the next wave after a small delay.

### FetchRandomLane()
Returns a random lane from the LaneHolder

### GameFinished()
Called when the game is finished. It calls AverageStats().

### AverageStats()
Makes an average of the stats of the game and sends them to the ** WriteStats()** function.

### WriteStats(FString RowName, FKCD_TypingStats Stat)
Writes the specified stats to the **Result.csv** file.

### GetValidShips(FName Letter)
Returns a list of every valid ship who’s next letter to hit is the one we seek. A valid ship is a ship that is not in the "destroyed" state.
 
# Cube
The cube is the player pawn of this game. It handles player inputs and what they do in the game world. It is also what manages the targeting system and the points.

### BeginPlay()
Subscribes to the KeyPress event of the player controller, sets up a few variables required later and fills up a map of the keys

### ShipDestroyed(AKCD_Ship* ship)
Effect of the ship's destruction for the cube. Mostly just interacts with the score

### KeyPress(FKey key)
Gives feedbacks of the key press and tries to hit a target. When the key is pressed, we call the NewTargets function to fill our current target and primary target variables, we then try to hit each ones. We get a list of ships missed by the hit and removes those ships from the secondary targets list. We update the key’s highlight and broadcast a change in score.

### KeyRelease(FKey key)
Gives feedback of the key released

### RemoveTarget(AKCD_Ship* Ship)
If it isn’t the primary target, removes the ship from the targets list and unsubscribe from the delegates. If it is the primary target, checks if it is dead and removes it from the targets if it is, then tries to get a new primary target.

### TranslateKeys(TArray<FName> KeysToTranslate)
Takes the FName of the letters and translates them to FKeys

### UpdateHighlight()
We fetch the possible letters to hit from the target list and then use the keys TMap association to highlight the matching keys. We also check if a key is no longuer present in the KeysToHighlight and call a function to unhighlight them.

### FindPrimaryTarget()
Checks the list of possible targets and sets the lowest one (closest to the city) as the primary target. Only done after a good input.

### ShipDestroyed(AKCD_Ship* Ship)
Called when a ship is destroyed. Adds score and removes the ship from the target list.

### VerifyCubeVisual()
Verifies that the cube visual is present and tries to fetch it again if it isn't. Returns whether it could find it or not.

### HighlightKeys(TArray<FKey> keysToHighlight)
Gives the highlight visual feedback and fills the HighlightedKeys list

### UnhighlightKeys(TArray<FKey> KeysToUnHighlight)
Removes the highlight visual feedback and removes the keys from the HighlightedKeys list

### UpdateMultiplicator(bool Success)
Increment or resets the multiplicators according to the Success variable

### NewTargets(const TArray<AKCD_Ship*>& ShipList)
Subscribes to the new ship’s destruction event and adds them to the target list. If no primary target is set, calls the function to find one.

### GetCurrentTargets()
Returns the list of targets
 
# GameUI
Class used for the main menu. It's only difference with the base widget class is the generation of a random identifier for the users.

### WriteNewUser()
Writes a randomly generated tag to the stats files

### GenerateUser()
Generates a random tag to create a link between the stats and a player

# GameMode
Only modifications made to Unreal’s base game mode was the addition of a reference for the LaneHolder and the WaveManager (called ShipSpawner since it englobes all the ships datas) and the CubeVisual (from the KVA plugin).

**The references are set in the BP of this class

### GetShipSpawner()
Returns the WaveManager reference.

###  GetLaneHolder()
Returns the LaneHolder reference.
 
# PlayerController
Only modifications done to Unreal’s base PlayerController is the addition of two events for the key press and release. Those events are called from the BP of this class.

### HandleKeyPressedDelegate(FKey key)
Handle of the KeyPressed delegate. Calls the KeyPressed event

### HandleKeyReleasedDelegate(FKey key)
Handle of the KeyReleaseddelegate. Calls the KeyReleasedevent

# WordDictionnary
Struct containing lists of words and the tier they belong to

# TypingWidget
class for the widget used in the sentence test

### NewSentence()
Fetches the sentence held in the sentence object

### LetterFeedback(bool wasRight)
Feedback when a letter is typed. Feedback changes according to whether or not it was the good one entered. It also verifies and handle if the letters before were of the same feedback state. This prevents markers to be around every one of the letters, it is only around blocks of the same state.

### BackspaceFeedback()
Feedback of deleting the previously typed letter. Just like LetterFeedback(), it also handles the feedback in blocs so it doesn't clash with the typing feedback.

### RemoveEndMarker(int Index, FString Sentence)
Removes the end marker at the specified index
*Does not verify if it actually is an end marker

### RemoveBeginningMarker(int Index, FString Sentence)
Removes the end marker at the specified index
*Does not verify if it actually is a beginning marker

### RefreshSentence()
Returns the modified sentence. Used in the BP to change the displayed text.

### TargetLetter(int index)
Add "current target" feedback to the specified index

### RemoveTarget(int index)
Removes "current target" feedback to the specified index

### RemoveMarker(int index)
Removes both beginning and ending markers

# TypingStats
Struct containing data of the user's inputs. Used for the research.

# Sentence
Actor handling the typing and it's effect on the sentence (not the feedback) during the typing test

### SetSentence(FString Sentence)
Set the current sentence and resets the variables used for it's handling. Also broadcasts that the sentence has been changed

### DivideLetters()
Divides the sentence in an array of letters and stores them in the LettersInstances variable

### Hit(FName Letter)
Tries to type the next letter and returns if the hit was successful. Also handles a part of the stats since this is where the inputs are used

### Backspace()
Deletes the last character entered and add a symbol (~) in the **TotalTypeInput** stat to represent a backspace

### EditDistance()
Distance between the wanted sentence and what was written

### WordsFromString()
Divides the sentence into individual words. Makes the handling of the sentence somewhat easier

### SentenceComplete()
Gathers the stats of this sentence for the data file and calls the write function for it. End the test if the required amount of sentences were completed. If not, starts a new sentence and broadcast the completion of the sentence.

### FetchNewSentence()
Fetches a random sentence in the sentence file. If the sentence was already used, tries again with the next one. <br>

* **A minimum number of sentences in the file matching the number of required sentences to type is required.**

### WriteStats(FString RowName, FKCD_TypingStats Stat)
Writes the specified stat to the stat file (**game folder -> KeycubeDefender -> Content -> TypingStats.csv**)

###TestOver()
Writes the average stats of the test, broadcasts the end of the test and destroy the actor

### HighlightCurrent()
Tell the cube to highlight the current letter

### UnhighlightCurrent()
Tells the cube to remove the highlight of the current letter

### KeyPress(FKey KeyParam)
Tells the cube to send the typing feedback on the letter

### AverageStats()
Returns an average of the test's stats

### GetCurrentIndex()
Returns the current index

### AdvanceIndex()
Advances the index if it can and calls the feedback functions

# PlayerScore
Struct containing the score and the name of a player












