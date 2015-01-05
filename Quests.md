quest_item - holds generic quest information, such as the name, description, # of stages, reward amount, as well as text for the NPC to say at each stage.

Quest_Database(Quest_DB) - holds a list of different quest_items.

Quest_Journal - holds a list of quest_items. contains functions to add/remove quest_items, as well as display its contents.

Quest Class - Children hold extra information regarding specific quests. Contains listener functions to update quest progress. These child classes are attached to specific NPCs, who then have the appropriate quest_item added to their Quest_Journal.