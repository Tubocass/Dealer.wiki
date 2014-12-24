The Inventory Class contains a List of Items, and functions to manipulate that List and interact with other Inventories.
- AddItem(int id) - Adds an item to the first available slot, or stacks items
- AddItem(Item item) - Adds an item to the first available slot, or stacks items
- ContainsItem(int id) - returns bool
- ContainsItemAt(in id) - returns int location
- ContainsItemAt(string name) - returns int location
- StartTrading(Inventory other) - sets bTrading to true and sets tradeInventory
- Trade(Item item) - moves items between this inventory and tradeInventory
- ItemAddedEvent(Item item) fires an event based on what was added to the inventory