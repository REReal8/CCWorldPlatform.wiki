The factory offers functionality to produce an item from ingredients based on recipes. Internally the factory has a list of recipes to produce items in either a crafting or smelting step.

It will sometimes occur that no direct crafting/ smelting recipe from the available ingredients exists but that multiple consecutive steps are required to produce the item.

How could we implement logic to resolve this?

### Example: Producing Torches from Logs
For example with only log's available it is possible to produce a torche by consecutively applying the following recipe steps.
* log => planks (crafting recipe)
* planks -> sticks (crafting recipe)
* log => charcoal (smelting recipe)
* charcoal + sticks => torches (crafting recipe)

