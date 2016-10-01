# So you want to know how you character is saved, eh? Look no more!

A little information about the database tables associated with saving a character before we jump into the process:
* **[saved_character](https://github.com/Enether/python_wow/wiki/saved_character-DB-table)** holds the general information about a character and the IDs in the tables listed below that are associated with the character.

* **saved_character_completed_quests** holds the names of the quests that the character has completed

* **saved_character_inventory** holds every item in the character's inventory. It specifically stores the item's unique item_template ID and the number of said item in the character's inventory

* **saved_character_killed_monsters** holds the monster's unique GUID (stored in the creatures table). It is worth mentioning that this table does not hold every single monster that a player has killed but rather monsters that are intended to be killed only once by a character in his game journey.

* **saved_character_loaded_scripts** holds the names of scripts that a character has seen.



## Saving a character is handled in the save_character.py module.
Said module:

1. Establishes a connection to the database and checks to see if the character we're trying to save already exists (has been saved).

   - 1.1 If the character exists, we load the IDs for the saved_character sub-tables directly from saved_character
   
   - 1.2 If the character does not exist, we use the `get_highest_free_id_from_table` function on each sub-table to get new IDs for the character.

2. Inserts the general information about a character in the `saved_character` table

3. Inserts the relevant information about a character in each of the `saved_character_xxx` sub-tables.

   - 3.1 Inserts information into the `saved_character_loaded_scripts` table, using the `save_loaded_scripts` function. It deletes the old rows with the ID we're using and for each loaded script in the character's `loaded_scripts` set, inserts the script's name into the table as a separate row

   - 3.2 Inserts information into the `saved_character_killed_monsters` table, using the `save_killed_monsters` function. It deletes the old rows with the ID we're using and for each killed monster in the character's `killed_monsters` set, inserts the monster's unique GUID into the table as a separate row

   - 3.3 Inserts information into the `saved_character_completed_quests` table, using the `save_completed_quests` function. It deletes the old rows with the ID we're using and for each completed quest in the character's `completed_quests` set, inserts the quest's name into the table as a separate row.

   - 3.4 Inserts information into the `saved_character_inventory` table, using the `save_inventory` function. It deletes the old rows with the ID we're using and for each item in the character's `inventory` dictionary, inserts the item's ID and the amount of said item the character has as a separate row.
         