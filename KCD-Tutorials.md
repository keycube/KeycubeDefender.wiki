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








