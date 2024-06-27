# Add or modify the list of waves
The WaveData Data Table is where the current list of waves can be found. The data structure used to create it contains a spawn speed to have a delay between each spawns, 3 numeral values to tell how many of each ships are in this wave and a speed modifier applied to the ships.

The currently used wave data can be found here : **Content->game->DataStruct->DT_WaveData**

Modifying any of those row will result in the modification of the wave linked to it
Adding a wave can be done simply by adding a new row.

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/d5ac634f-f8f6-45ee-8015-e24ad9440ddb)

To create a new WaveData table, you can create a Data Table of the KCD_WaveData type.
Once this new WaveData is created and filled, you must change it in the WaveManager

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/f26f2ff8-ff2a-488d-8914-d2622da802bd)
