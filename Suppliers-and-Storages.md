**note: the concepts on this page are currently being developed**

# Enterprises offering services for minecraft items
Most enterprises offer services on minecraft items. 

We identify two different type of item-service-offering enterprises; [Supplier](Suppliers-and-Storages#supplier)s and [Storage](Suppliers-and-Storages-#storage)s.

## Supplier 
A Supplier is an enterprise that offers services to provide (supply) items. 

For an enterprise to be a Supplier it needs to implement the following services 

### Can_ProvideItems_QSrv          
This query service answers the question whether the Supplier can currently provide multiple instances of a specific item. 

The service should have this format:

        Can_ProvideItems_QSrv             - whether the Supplier can (currently) provide multiple instances of a specific item

It is envisioned that future implementations of this service temporarily (i.e. for a few ticks) reserves items for a `ProvideItemsTo_ASrv` service call. This could be implemented by this service returning a temporary `reservationKey` that is to be supplied by `ProvideItemsTo_ASrv`. 

### NeedsTo_ProvideItemsTo_SSrv
This sync services return the needs for the Supplier to provide specific items to a [Storage](Suppliers-and-Storages-#storage).

The service should have this format:

        NeedsTo_ProvideItemsTo_SSrv       - whether the Supplier can (currently) provide multiple instances of a specific item


### ProvideItemsTo_ASrv
This async services provides multiple instances of a specific item to a [Storage](Suppliers-and-Storages-#storage) destination.

The service should have this format:

        ProvideItemsTo_ASrv               - providing multiple instances of a specific item to a Storage destination



### Old

        CanProduce_QSrv             - whether the Producer can produce a specific item

        ItemsAvailableVia_SSrv      - providing if a set of items are available at the Supplier.
        GetItemsIntoTurtle_ASrv     - ensuring a set of items are gathered in the Supplier and transferred to the inventory of a turtle.
        

## Storage
For an enterprise to be a Storage it needs to implement the following services:

### PutItemsFromTurtle_ASrv

        PutItemsFromTurtle_ASrv     - ensuring a set of items are transferred from the inventory of a turtle to the Storage.

# Item Host Overview
These are the currently foreseen Item Hosts:

| Enterprise/ Item Host | Supplier | Storage | Producer | 
| --------------------- |:--------:|:--------:|:--------:|
| enterprise_turtle     | yes      | yes     | no       |
| enterprise_chests     | yes      | yes     | no       |
| _enterprise_storage_  | yes      | yes     | no       |
| enterprise_shop       | yes      | no      | no       |
| enterprise_factory    | no       | no      | yes      |
| _enterprise_wood_     | no       | no      | yes      |

Some enterprises implement their services in terms of these different enterprise types. 
* The `enterprise_isp` offers services to transport items from a generic Supplier to a generic Storage. 
* The `enterprise_shop` offers services for ordering items. It implements it's services by using services of Suppliers as well as of Producer enterprises. The `enterprise_shop` is itself a Supplier and could be seen as a generic Supplier.
* The `enterprise_storage` offers services for both storing and retrieving items. It implements it's services by using services of Storages and Suppliers . The `enterprise_storage` is itself a Storage (and Supplier) as well and could be seen as the generic enterprise for these types.
