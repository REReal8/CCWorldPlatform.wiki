# Item Host Types
Item Hosts are enteprises that offer certain services on minecraft items.

There are 3 different types of Item Hosts

## Item Source
For an enterprise to be a Source it needs to implement the following services:

        GetItemsIntoTurtle_ASrv     - ensuring a set of items are gathered in the ISH and transferred to the inventory of a turtle.

## Item Store
For an enterprise to be a Store it needs to implement the following services:

        PutItemsFromTurtle_ASrv     - ensuring a set of items are transferred from the inventory of a turtle to the ISH.

## Item Producer
For an enterprise to be a Producer it needs to implement the following services:

        ProduceItem_ASrv            - producing multiple instances of a specific item and having them delivered at a certain destination
        CanProducte_QSrv            - whether the Producer can produce a specific item

# Item Host Overview
These are the currently foreseen Item Hosts:

| Enterprise/ Item Host | Source  | Store  | Producer | 
| --------------------- |:-------:|:------:|:--------:|
| enterprise_turtle     | yes     | yes    | no       |
| enterprise_chests     | yes     | yes    | no       |
| _enterprise_storage_  | yes     | yes    | no       |
| enterprise_shop       | yes     | no     | no       |
| enterprise_factory    | no      | no     | yes      |
| _enterprise_wood_     | no      | no     | yes      |



