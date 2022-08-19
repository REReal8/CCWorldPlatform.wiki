# The challenge of possible multiple production steps
The Factory offers functionality to produce an item from ingredients based on recipes. Internally the factory has a list of recipes to produce items in either a crafting or smelting step.

It will sometimes occur that no direct crafting/ smelting recipe from the available ingredients exist but that multiple consecutive steps are required to produce the item.

How could we implement logic to resolve this? Ideally we could do so in such a way that the `requesting code` (i.e. the (?enterprise) code that calls the `ProduceItem` service of the `enterprise_factory`) of the item does not have to distinquish between an item for which the Factory has a direct recipe from "available" ingredients and one for which it has not.

### Example: Producing `minecraft:torch`
For example with only log's available it is possible to produce a torch by consecutively applying the following 4 recipe steps.
* log => planks (crafting recipe)
* planks -> sticks (crafting recipe)
* log => charcoal (smelting recipe)
* charcoal + sticks => torches (crafting recipe)

We would like to be able to do

`enterprise_factory.ProduceItem({itemName = "minecraft:torch", itemAmount=1}, "coreassignment.Dummy_Callback", {"some callback data"})`

to produce 1 `minecraft:torch` from several `minecraft:birch_log` in a similar way as we would do

`enterprise_factory.ProduceItem({itemName = "minecraft:furnance", itemAmount=1}, "coreassignment.Dummy_Callback", {"some callback data"})`

to produce 1 `minecraft:furnance` from 8 `minecraft:cobblestone`.

# How to resolve this challenge?
The key of this challenge probably lies in *locating* the **ingredients**.

We want the `requesting code` 
* to be able to request the production of an item by means of one `enterprise_factory` service `ProduceItem`.
* without it knowing <ins>which</ins> ingredients are needed (as we want this to be internal information of the factory).

At the same time we want the factory `ProduceItem code`
* to be able to produce an item <ins>from</ins> ingredients base on one (or more) of it recipe's.
* without it knowing <ins>where</ins> the ingredients are "located".

The `ProduceItem code` does need a way to <ins>get</ins> the ingredients such that it can produce the item.

# How to get the ingredients?
So how can 
* the `ProduceItem code` <ins>get</ins> ingredients 
* without `ProduceItem code` knowing <ins>where</ins> they are "located
* and without the `requesting code` <ins>which</ins> are needed?

What could work is to use some sort of [locator](https://www.oxfordlearnersdictionaries.com/definition/english/locator?q=locator), i.e. a generic mechanism for finding ingredients. A way to implement this could be by using the concept of *Uniform Resource Locator's* as [described on this wiki page](Uniform-Resource-Locators).

I think it is acceptable for the `requesting code` to supply the `ProduceItem code` with an `ingredientURL` locating <ins>where</ins> ingredients can be retrieved. After all it wants something (an item) to be produced and it is known (from the definition of) the Factory `ProduceItem` service that ingredients are needed to do so. It just does not want to know <ins>which</ins> ingredients but it could know <ins>where</ins> they can be retrieved. (*Note that we could also chose to have `ProduceItem code` have a generic ingredient `ingredientURL` but that would deminish the flexibility to use a different `ingredientURL` if another piece of `requesting code` would want to use a different `ingredientURL`.*)

So, if the `ProduceItem` service is supplied an `ingredientURL` to locate the ingredients it needs to produce the item it does not know <ins>where</ins> they are. But by using the [URL mechnanism](Uniform-Resource-Locators) it does know how to <ins>get</ins> them. 

### Example: Producing `minecraft:torch` using an `ingredientURL`
The `requesting code` does a call

`enterprise_factory.ProduceItem({itemName = "minecraft:torch", itemAmount=1, ingredientURL = "some URL"}, "coreassignment.Dummy_Callback", {"some callback data"})`

`ProduceItem` consecutively does the following
1. it first looks up the recipe for a `minecraft:torch`
2. after that it queries the `ingredientURL` for the availability of the ingredients. 
3. if one or more ingredients are not available by the `ingredientURL` it will lookup a recipe to produce those ingredient itself
4. it will then query the `ingredientURL` for those ingredients. 
5. these step are repeated until `ProduceItem` finds a path is to produce the item (from a combination of it's recipes and ingredients to be supplied by the `ingredientURL`.)
6. if no such path is found the service will return a failure to produce the items.
7. if it does find a path it will obtain all ingredients from the `ingredientURL`
8. after that it will apply the recipe steps in the correct order to finally produce the requested item

# What is needed to make this work?
As said `requesting code` needs to have (or be able to obtain) an `ingredientURL` (i.e. the "`sourceIngredientURL`") that it supplies to `ProduceItem`.

Furthermore `ProduceItem` needs to have access to two services:
1. A sync service to check the availability of an ingredient at the requesters `sourceIngredientURL`.
2. A async service to obtain (<ins>get</ins>) ingredients from the requesters `sourceIngredientURL` to a local `produceIngredientURL` it wants them to be.

It depends on the version of the Factory site what the local `produceIngredientURL` is. For the simple (v0 en v1) versions it should be (the inventory of) the turtle that will/ should perform the actual producing (crafting or smelting). For a more higher level Factory site it is expected that intermediate chests (local) to the Factory site are used. For a huge Factory site a (local) Storage might even be more appropriate.

There needs to be an enterprise that can offer at least these two services. The current idea is to create a new enterprise "Item Service Provider" (i.e. `enterprise_ISP`). Possible name and way to use these services than become
1. `enterprise_ISP.ItemsAvailableAt(itemQueryURL)`
2. `enterprise_ISP.TransferItemsFromTo(fromItemQueryURL, toItemURL)`
