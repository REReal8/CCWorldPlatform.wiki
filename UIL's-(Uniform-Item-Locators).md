# The need to locate minecraft items
Within a CCW we often need to be able to locate minecraft items (like e.g. `minecraft:birch_log`). 

Items can be in all kinds of "locations" like in the inventory of a turtle, in a chest, in a storage system, etc. 

We might also have the wish to reference items in a more "virtual" item "location". An example of this might be a Store from which an item can be retrieved. Conceptually one could think of a Forest (or any other production facility) as a virtual location from which an item can be retrieved.

# Uniform Item Locator (UIL)
It would be usefull to be able to reference all those different item "locations" in a uniform way. This would allow for the referencing of item handling within enterprise services, including their interaction, in the same uniform way.

Inspired by the widely used [URL](https://en.wikipedia.org/wiki/URL) concept for referencing web resources. We introduce the CCW concept of Uniform Item Locators (UIL's for short). 

## UIL syntax
We chose to adopt the [URI syntax](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier#Syntax) to specify UIL's.

The UIL syntax is defined by using the following [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) components
* A **scheme** component `ccwip` which stands for Computer Craft World Item Protocol.
* An **authority** component consisting of
    * a **host** subcomponent consisting of the name of xxx (e.g. `inventory`, `chest`, `storage`, `store`)
    * an optional **port** subcomponent (e.g. to identify which turtle (by `computer id`))
* An optional **path** component identifyng a path within the **host** (e.g. a specific place within a storage, i.e. a `site` and a specific `chest`)
* An optional **query** component consisting of a list of key, value pairs with
    * **key** defined as the minecraft name of the item (like e.g. `minecraft:birch_log`)
    * **value** defined as the amount of items (like e.g. `4`) that are referenced


