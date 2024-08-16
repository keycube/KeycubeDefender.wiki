## IMPORTANT NOTICE
If you plan on making a new build, please note that the text file containing the list of phrases has to be manually placed in the content file of the build (**game folder -> KeycubeDefender -> Content -> phrases.txt**)

# Add or modify a list of words
The WordBank is where the list of words usable by the ships are stored. It is divided in 3 lists of strings, one for each ships tier This allows for a quick change in the words used.

The currently used WordBank can be found here : **Content->game->DataStruct->DT_WordBank_ENG**

To modify the words, we can simply select a tier and change the list elements.
To add a new word in a tier, we can add an element to the Word List of this tier.

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/d9caf133-c48e-4456-99c3-fccfab96c3ca)

To create a new WordBank table, we can create a Data Table of the KCD_WordBank type.
Once this new WordBank is created and filled, we must change it in the WaveManager

![image](https://github.com/keycube/KeycubeDefender/assets/71521782/66223819-7257-4409-b02f-2e1995bdfc54)

# Add or modify the sentence list

* **WARNING : A minimum number of sentences in the file matching the number of required sentences to type is required.**

The typing test relies on a list of sentences from which the test pulls sentences. This list can be accessed in the **game folder -> KeycubeDefender -> Content -> phrases.txt**. Every line is a possible sentence from which the game will randomly select. To change or modify this list, either replace the current one with a new one using the same name or simply open the current file in a text editor and modify it.

![image](https://github.com/user-attachments/assets/f0c7c03f-92c9-4216-8bcc-e66c56cc7acd)
![image](https://github.com/user-attachments/assets/905e2818-0f9f-4e04-ad32-3b8a3dc13fca)

# New user for the typing test
Test data are collected during the game. These datas are to be used to see the progression of a user using this game. In order to separate a new user, a function was added to create a random user tag (making the person and the data harder to link together). This function can be seen in the main menu of Keycube Defender. <br>

* Please note that the file will still be created if no new user are written and there is no file, but no user tag will be added.

![image](https://github.com/user-attachments/assets/c3c6e069-fb9f-47ec-88bd-35c726692d27)
![image](https://github.com/user-attachments/assets/4d943aa0-a9a4-4411-bf5b-4dca7af2f258)


# Get and use the collected data
The collected data is gathered in both the **game folder -> KeycubeDefender -> Content -> ShipStats.csv** (for the ship game) and the **game folder -> KeycubeDefender -> Content -> TypingStats.csv** (sentences) files. After accessing those files, the result can be used directly due to them being in a csv format.

* Shipstats
![image](https://github.com/user-attachments/assets/55ca53a7-d2e4-4a6e-b739-56167166e582)

* TypingStats
![image](https://github.com/user-attachments/assets/e54821d6-0b6e-423d-b689-07b889695c3c)






