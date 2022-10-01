# Enterprises offering services for minecraft items
Most enterprises offer services on minecraft items. 

We identify 3 different type of item-service-offering enterprises; [Supplier](Suppliers,-Storages-and-Producers#supplier)s, [Storage](Suppliers,-Storages-and-Producers#storage)s and [Producer](Suppliers,-Storages-and-Producers#producer)s.

Some enterprises implement their services in terms of these different enterprise types. The `enterprise_isp` offers services to transport items from a generic Supplier to a generic Storage. The `enteprise_shop` offers it's (generic) Supplier services using other Suppliers and Producers. The `enterprise_storage` offers it's (generic) Supplier and Storage services using other Suppliers and Storages.

## Supplier
For an enterprise to be a Supplier it needs to implement the following services:

        GetItemsIntoTurtle_ASrv     - ensuring a set of items are gathered in the Supplier and transferred to the inventory of a turtle.

## Storage
For an enterprise to be a Store it needs to implement the following services:

        PutItemsFromTurtle_ASrv     - ensuring a set of items are transferred from the inventory of a turtle to the Storage.

## Producer
For an enterprise to be a Producer it needs to implement the following services:

        ProduceItem_ASrv            - producing multiple instances of a specific item and having them delivered at a certain item destination
        CanProducte_QSrv            - whether the Producer can produce a specific item

# Item Host Overview
These are the currently foreseen Item Hosts:

| Enterprise/ Item Host | Supplier | Storarge | Producer | 
| --------------------- |:--------:|:--------:|:--------:|
| enterprise_turtle     | yes      | yes      | no       |
| enterprise_chests     | yes      | yes      | no       |
| _enterprise_storage_  | yes      | yes      | no       |
| enterprise_shop       | yes      | no       | no       |
| enterprise_factory    | no       | no       | yes      |
| _enterprise_wood_     | no       | no       | yes      |



