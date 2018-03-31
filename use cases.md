# Full flow

## How user gets his/her file on the bot side?

a) User uploads file '.xmind' through the telegram to the Bot;

b) User sends a command to create a new file ```create file <name of file```;


## File commands

User sends a command ```select <file name>``` and Bot stores chosen file as a current file.

User can ask Bot to show the list of already existing files on the Bot side ```list files``` the Bot lists all files and virtual ids (index of files starting from 1).

User can ask Bot to delete the file by file name ```delete file <id>``` (id is a virtual id after list command). If user does this command on current file then Bot has to re-ask User if he wants to perform this action. If user confirms operation then Bot has to delete file and remember that there is no chosen file.


## Operations on '.xmind' file

### Child nodes

User can ask for the list of nodes on current file ```list child nodes``` then the Bot will show only those nodes which are children of the current level and virtual ids (index of nodes starting from 1).

User can add child to the current node by performing a command ```add node <name of the node>```.

User can delete node by performing a command ```delete node <id>``` (id is a virtual id after list command).

User can select a child node by performing a command ```select node <id>``` (id is a virtual id after list command).

### Topics

User can ask for the main topic ```main topic``` then the Bot will find **main topic** and display it and virtual id (index of topics starting from 1).

User can pick the topic by id ```select topic <id>``` and it will be **the current topic** from which user can go deeper.

User can create a main topic in **an empty** sheet ```create topic <topic name>```.

### Sheets

User can ask for the list of sheets in the file ```list sheets``` the the Bot will show the list of all lists file has and virtual ids (index of sheets starting from 1).

User can select the sheet by id ```select sheet <id>``` and this sheet will be **the current sheet**.

User can delete the sheet by performing a command ```delete sheet <id>``` (id is a virtual id after list command).

User can create a sheet by performing a command ```create sheet <sheet name>```.



