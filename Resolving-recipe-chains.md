# The challenge of possible multiple production steps
The factory offers functionality to produce an item from ingredients based on recipes. Internally the factory has a list of recipes to produce items in either a crafting or smelting step.

It will sometimes occur that no direct crafting/ smelting recipe from the available ingredients exists but that multiple consecutive steps are required to produce the item.

How could we implement logic to resolve this? Ideally we could do so in such a way that the requester of the item (i.e. the code that calls the `ProduceItem` service of the `enterprise_factory`) does not have to distinquish between an item for which the factory has a direct recipe from "available" ingredients and one for which it has not.

### Example: Producing `minecraft:torch` from `minecraft:birch_log`
For example with only log's available it is possible to produce a torche by consecutively applying the following 4 recipe steps.
* log => planks (crafting recipe)
* planks -> sticks (crafting recipe)
* log => charcoal (smelting recipe)
* charcoal + sticks => torches (crafting recipe)

We would like to be able to do

`enterprise_factory.ProduceItem({itemName = "minecraft:torch", itemAmount=1}, "coreassignment.Dummy_Callback", {"some callback data"})`

to produce 1 `minecraft:torch` from several `minecraft:birch_log` in a similar way as we would do

`enterprise_factory.ProduceItem({itemName = "minecraft:furnance", itemAmount=1}, "coreassignment.Dummy_Callback", {"some callback data"})`

to produce 1 `minecraft:furnance` from 8 `minecraft:cobblestone`

# How to resolve this challenge?
The key of this challenge probably lies in the "availability" of the ingredients. 

...