# The need to locate minecraft items and resources
Within a CCWP we often need to be able to locate minecraft items (like e.g. `minecraft:birch_log`). 

Items can be in all kinds of "locations" like in the inventory of a turtle, in a chest, in a storage system, etc. 

We might also have the wish to reference items in a more "virtual" item "location". An example of this might be a Shop from which an item can be retrieved. Conceptually one could even think of a Forest (or any other production facility) as a virtual location from which an item can be retrieved.

# Uniform Resource Locator (URL)
It would be usefull to be able to reference all those different resources in a uniform way. This would, amongst other things, allow for the referencing of item handling within enterprise services, including their interaction, in the same uniform way.

Inspired by the widely used [URL](https://en.wikipedia.org/wiki/URL) concept for referencing web resources. We introduce the CCW concept of Uniform Resource Locator's (URL's for short). 

## CCWP URL syntax
We chose to adopt the [URI syntax](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier#Syntax) to specify URL's.

The URL syntax is defined by using the following [URI](https://en.wikipedia.org/wiki/Uniform_Resource_Identifier) components
* A **scheme** component `ccwprp` which stands for Computer Craft World Platform Resource Protocol.
* An **authority** component consisting of
    * a **host** subcomponent consisting of a registered name (e.g. `turtle` (typically it's inventory), `chests`, `storage`, `shop`)
    * an optional **port** subcomponent (e.g. to identify which turtle (by `computer id`))
* An optional **path** component identifyng a path within the **host** (e.g. a specific place within the storage, i.e. a `site` and a `chest`)
* An optional **query** component consisting of a list of key, value pairs with typically (but not necessary exclusively)
    * **key** defined as the minecraft name of an item (like e.g. `minecraft:birch_log`)
    * **value** defined as the amount of items (like e.g. `4`) that are referenced

## CCWP URL examples
* `ccwprp://turtle` to locate the current turtle (i.e. the turtle that is to execute code that is based on the URL).
* `ccwprp://turtle:29` to locate turtle with `computer id=29`.
* `ccwprp://turtle:29/slot=6/` to locate inventory `slot 6` within the turtle with `computer id=29`.
* `ccwprp://turtle?minecraft:birch_log=3&minecraft:torch=5` to locate `3` `minecraft:birch_log`'s and `5` `minecraft:torch`'s within the inventory of the current turtle.
* `ccwprp://chests/id=30:25/` to locate the chest with `id=30:25` in the chests enterprise.
* `ccwprp://world/x=12/y=12/z=1/` to locate the [location]() `{x=12, y=12, z= 1}` in the minecraft world. 
* `ccwprp://storage/site=1/chest=7` to locate chest `7` within site `1` of the Storage.
* `ccwprp://shop` to locate the Shop.

Note that the above examples are in the URI string notation format. We have however chosen to implement a URL in terms of a lua table consisting of an array of the various URI (sub)components as `{key = value}` pair. For example we have `url = {scheme="ccwprp", authority="world", path={x=12, y=12, z= 1}, query={"minecraft:torch"=5, "minecraft:birch_log"=3}}` where the scheme is hidden as it is implicit within CCWP.

## CCWP Resource types
Although URL's within CCWP originate from the need to locate **items**, the concept of a uRl is broader and can be used to locate any **resource**. Currently within CCWP we identify ("locate") these Resource types with URL's
* Minecraft **Items** (e.g. `3` `minecraft:birch_log`'s or `5` `minecraft:torch`'s (or a combination of different items))
* **Host**, typically an CCW enterprise (e.g. a turtle, chest, storage or factory)

It is recommended for the name of a LUA variable representing a URL to depict the **resource type** it is locating, examples are
* `destinationHostLocator` or `materialsHostLocator` for an **Host** resource and
* `queryItemsLocator` or `materialsItemsLocator` for an **Items** resource.
