# Add or modify the list of waves
The WaveData Data Table is where the current list of waves can be found. The data structure used to create it contains a spawn speed to have a delay between each spawns, 3 numeral values to tell how many of each ships are in this wave and a speed modifier applied to the ships.

The currently used wave data can be found here : **Content->game->DataStruct->DT_WaveData**

Modifying any of those row will result in the modification of the wave linked to it
Adding a wave can be done simply by adding a new row.

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/d5ac634f-f8f6-45ee-8015-e24ad9440ddb)




To create a new WaveData table, we can create a Data Table of the KCD_WaveData type.
Once this new WaveData is created and filled, we must change it in the WaveManager

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/f26f2ff8-ff2a-488d-8914-d2622da802bd)


# Add or modify a list of words
The WordBank is where the list of words usable by the ships are stored. It is divided in 3 lists of strings, one for each ships tier This allows for a quick change in the words used.

The currently used WordBank can be found here : **Content->game->DataStruct->DT_WordBank_ENG**

To modify the words, we can simply select a tier and change the list elements.
To add a new word in a tier, we can add an element to the Word List of this tier.

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/d9caf133-c48e-4456-99c3-fccfab96c3ca)




To create a new WordBank table, we can create a Data Table of the KCD_WordBank type.
Once this new WordBank is created and filled, we must change it in the WaveManager

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/66223819-7257-4409-b02f-2e1995bdfc54)

