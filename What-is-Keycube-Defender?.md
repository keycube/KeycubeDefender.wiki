
![image](https://github.com/user-attachments/assets/edcc0162-d491-43ad-8bd1-c4937ffb07ff)

Keycube Defender is a game made with Unreal Engine 5. The game has the purpose teaching people how to use the Keycube, a new input system for computers design to allow usage while in movement to fight against a sedentary lifestyle. 

Keycube Defender is a spelling game where the player must use the Keycube to defeat spaceships trying to invade CubeTown. To destroy those invaders and protect the town, the player must spell the words on the ships. 

The game gets progressively harder, with bigger ships appearing more and more and with their speed getting higher and higher. Both dexterity and a good grasp of the Keycube’s layout, which develops during the game, will be necessary in order to protect the city!

# Precisions on the game's systems

### The game

The game itself is fairly simple to get a grasp of. Launching the main game will put you in the middle of the ship's invasion

![image](https://github.com/user-attachments/assets/fa1a522f-cd55-4a62-961c-37af0e1ad0f6)

To progress trough the waves, the player has to destroy every ships of the current wave by typing the word associated with them.

### Waves

Waves are managed and created during the game, making it "infinite".

Progressing trough the waves, ships will spawn according to some simple math (explained in the ship section). 
The spawn time and speed multiplicators of the ships will be adjusted according to this : BaseSpeed * ( 1 + (waveIndex / Dampener)). This way, the ships themselves will get progressively harder to deal with due to their faster spawn time and speed.

![image](https://github.com/user-attachments/assets/c2716862-5158-443f-923c-00ebcc0b666f)


### Ships

As the game goes on, other tiers will also appear, making the game a bit harder every wave

![image](https://github.com/user-attachments/assets/cef361a9-2402-4c23-aeb8-7de902eb117c)

There are three types of ships, each having a slight difference

Tier 0 ships are faster than the other ships, but they also have the least amount of letters. They also are the ones that will spawn the most often, with the wave number being the amount of them that will spawn this wave. They are usually the ones that needs to be focused first due to their speed and numbers

![image](https://github.com/user-attachments/assets/d311dcba-5be5-42a8-b751-75ba210e3481)

Tier 1 ships are a middle ground. The are a bit slower than tier 0 ones, but they have access to bigger words. There are 0.4 x the wave number amounts of them in each waves, making them appear a bit less than the tier ones. They can be easily managed since they are not as fast as tier 0 ships and are slightly slower, but mixed with the numbers of tier 0's, they can be hard to manage if left unchecked for too long.

![image](https://github.com/user-attachments/assets/ca73c074-9b30-42c0-8a5c-43cb61cde404)

Tier 2 ships are the bulky type. They are slow, but the have access to the biggest words. There are only 0.2 x the wave number amounts of them in each waves, making them the lowest in numbers during waves and not spawning before wave 5. Due to it's low speed, this ship is easy to manage during the early waves since you have time to manage the faster ships first, but as waves progresses, it becomes more dangerous to ignore them for too long. Their longer words make them harder to deal with last second compare to the other tiers, but it also makes them take more time to deal with early, leaving more space for the other ships to advance.

![image](https://github.com/user-attachments/assets/137d9f4e-6e16-491c-9e21-50aca3410715)


### Targetting

While typing, ships are targeted. 

The main target (red marker and blue text) is selected according to the letter typed and to which ship with that letter is the lowest. The main target will not loose it's word progression if the wrong letter is typed.

The others will be marked as "alt" targets (orange marker and yellow text). They will loose their progression if an input not associated to them is pressed. (It is normal to loose those targets often as they are not meant to be the one the player is currently focused on). If a primary target is destroyed and some alt targets still have progression on them, the lowest ship will become the main target.

Destroying alt targets at the same time as a main, or still having an alt target when the main one is destroyed will result on a combo. The point system, which the combo is a part of, will be explained later.

![image](https://github.com/user-attachments/assets/f6c106e5-5370-48d3-b490-b9b896bef254)

### Point system

The point system is how the game adds the points of the player. A few factors impact how many points someone will get like making a combo or by keeping the multiplicator up. The base score is affected by the correct letters typed and the destruction of ships. The multiplicators will then be applied to those base points.

Here is the basic math of how the score is added : Score += Base Points * (Score Multiplicator * ( 1 + Combo))

A combo is when a ship is destroyed while another ship has the main target OR when the main target ship is destroyed and is given to an alt target that already had progression on it's word. 
Using combos is the most efficient way to accumulate a lot of points fast since it multiplies by 1 + combo the score already multiplied by the multiplicator. Keeping a combo up is hard since not meeting these requirement will reset it. The random words given to the ships makes it even harder to accumulate a good combo since there is no patterns of words to follow.

The multiplicator is like a rhythm game's combo bar. It fills up a bar and, once filled, gives a + 1x multiplicator to all the points earned from that point. If a wrong input is done, this multiplicator will reset back to 1 and the bar will need to be filled again.
An input is considered wrong only if no ships have that input as their next letter.

![image](https://github.com/user-attachments/assets/0d01410e-bd23-4e73-af12-958991d2e5f2)

*Score in green, combo in red and multiplicator in yellow

# Options






# Typing test
 A typing test is integrated in the game. This test gives 5 sentences to complete and shows you the words per minute and the error rate. The result showed in the test is the average, but an csv document can be found which contains the stats for each of the sentences.

![image](https://github.com/user-attachments/assets/f3e5943e-07ed-4607-8fc7-f811eab3d412)

![image](https://github.com/user-attachments/assets/d677be4e-db56-46f6-96e7-236c4a6220dd)

During the test, the good letters imputed will be displayed in green, the bad in red and the current will be white and underlined.

![image](https://github.com/user-attachments/assets/82939e03-d05d-4fb5-a719-331938251692)

As the UI says, pressing enter will prompt the next sentence and display the updated average stats

![image](https://github.com/user-attachments/assets/bf533369-b3a6-471e-a60d-43ad35b3994a)

Once the test is over, the player will see his stats and be asked to return to the main menu

![image](https://github.com/user-attachments/assets/3d016cf8-5c4d-4f92-991c-18a5ffe57a79)

* The file containing the stats can be found in the game folder -> KeycubeDefender -> Content -> TypingStats.csv

* * **WARNING** If a new build is added, please note you will need to add a text file named "phrases.txt" in the game folder -> KeycubeDefender -> Content. Not adding this file will cause an error and a crash due to the sentences needed being missing

# The cube

The cube itself is a plugin. The KVA plugin was created with this game to allow the usage of a visual representation of the keycube.

Here are some of it's useful functionality

### Cube options
The cube has a few options that can be customized to the player's taste. These options include hiding the cube, disabling the rotation, inverting the rotation and multiple options to enable or disable highlight

![image](https://github.com/user-attachments/assets/2b5006b3-7de7-4730-968d-625b4d1e9742)


### Cube Layout

In the cube's options, it is possible to modify the layout of the cube. There are two ways to do so : 

1. Use the in-game cube layout tool.
It is a display of the keys where clicking on one opens the prompt to modify it's linked letter.

![image](https://github.com/user-attachments/assets/735bfb9b-edee-4202-8981-5673e8797677)

![image](https://github.com/user-attachments/assets/2fe725c3-e72e-4bb8-be92-09cad2cfc762)

2. Modify the layout file
This is a bit more complicated. Once a layout is saved, it is written as a text file where every line is a key.

If we are to look at the cube, this is how it would be represented : 

![image](https://github.com/user-attachments/assets/cb9c307c-b08a-4247-a870-4f5a012a0182)

Special keys are written as words (ex : Semicolon)

* This file can be found in game folder -> KeycubeDefender -> Content -> InputLayout.txt

### Choice of cube

The cube options also include a way to choose which cube will be displayed. This way, the user can choose between front facing and back facing keys.
The cube selected is saved using Unreal's save system, so the choice will stay between sessions.

The choice is done simply by clicking on one of the two. The selected cube will be highlighted and saved.

![image](https://github.com/user-attachments/assets/86b74652-b87e-4c95-b2f0-46c872210103)





