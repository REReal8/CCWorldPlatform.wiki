# Types of Item Services
Most enterprises offer services on minecraft items. 

We identify two different type of item-service-offering enterprises; [Supplier](Suppliers-and-Storages#supplier)s and [Storage](Suppliers-and-Storages#storage)s.

## Supplier 
A Supplier is an enterprise that offers services to provide (supply) items. 

For an enterprise to be a Supplier it needs to implement the following services 

### ProvideItemsTo_ASrv
This async service provides multiple instances of a specific item to a [Storage](Suppliers-and-Storages#storage) destination.

The service should have this format:

    function ProvideItemsTo_ASrv(serviceData, callback, callbackData)
    --[[
        This async public Supplier service provides specific items to a Storage.

        Return value:
            nil

        Async service return value (to callback):
                                            - (table)
                success                     - (boolean) whether the service executed correctly
                destinationItemsLocator     - (URL) locating the final Storage and the items that where transferred to it
                                                (upon service succes the "host" component of this URL should be equal to storageLocator, and
                                                the "query" should be equal to orderItems)

        Parameters:
            serviceData                     - (table) data for the service
                itemsLocator                - (URL) locating the items to provide
                                                (the "base" component of the URL specifies the Supplier that provides the items)
                                                (the "query" component of the URL specifies the items)
                storageLocator              - (URL) locating the Storage where the items need to be provided to
                ingredientsSupplierLocator  - (URL) locating where the production ingredients can be retrieved
                assignmentsPriorityKey      - (string) priorityKey that should be set for all assignments triggered by this service
            callback                        - (string) name of function to call once service is ready
            callbackData                    - (table) data to supply to callback function
    ]]

        -- check input

        -- implementation
    end

where at some point the service should cause the call of the `callback` function with the requested return values.

### Can_ProvideItems_QSrv          
This query service answers the question whether the Supplier can provide specific items

The service should have this format:

    function Can_ProvideItems_QSrv(serviceData)
    --[[
        This sync public query service answers the question if this Supplier can provide specific items.
        
        Return value:
                                    - (table)
                success             - (boolean) whether the answer to the question is true

        Parameters:
            serviceData             - (table) data to the query
                itemName            - (string) name of item to provide
    --]]

        -- check input

        -- implementation

        -- end
        return {
            success         = true, -- or false if the items can not be returned
        }
    end

It is envisioned that future implementations of this service temporarily (i.e. for a few ticks) reserves items for a `ProvideItemsTo_ASrv` service call. This could be implemented by this service returning a temporary `reservationKey` that is to be supplied by `ProvideItemsTo_ASrv`. 

### NeedsTo_ProvideItemsTo_SSrv
This sync service return the needs for the Supplier to provide specific items to a [Storage](Suppliers-and-Storages#storage).

The service should have this format:

    function NeedsTo_ProvideItemsTo_SSrv(serviceData)
    --[[
        This sync public service returns the needs for a Supplier to provide specific items to a Storage.
        
        Return value:
                                            - (table)
                success                     - (boolean) whether the service executed correctly
                fuelNeed                    - (number) amount of fuel needed to provide items
                ingredientsNeed             - (table) ingredients needed to provide items

        Parameters:
            serviceData                     - (table) data to the query
                itemsLocator                - (URL) locating the items to provide
                                                (the "base" component of the URL specifies the Supplier that provides the items)
                                                (the "query" component of the URL specifies the items)
                storageLocator              - (URL) locating the Storage where the items need to be delivered to

                ingredientsSupplierLocator  - (URL) optionally locating another Supplier where needed ingredient items for the Supplier could be retrieved
    --]]
        -- check input

        -- implementation

        -- end
        return {
            success         = true,
            fuelNeed        = fuelNeed,
            ingredientsNeed = ingredientsNeed,
        }
    end

## Storage
A Storage is an enterprise that offers services to store items.

For an enterprise to be a Storage it needs to implement the following services:

### GetItemsIntoTurtle_ASrv     
This async service ensures a set of items are gathered in the Supplier and are transferred to the inventory of a turtle.

The service should have this format:

        GetItemsIntoTurtle_ASrv           - ensuring a set of items are gathered in the Supplier and transferred to the inventory of a turtle.

_note: to be extended with full syntax including parameters and return values_        

### PutItemsFromTurtle_ASrv

The service should have this format:

        PutItemsFromTurtle_ASrv     - ensuring a set of items are transferred from the inventory of a turtle to the Storage.

_note: to be extended with full syntax including parameters and return values_

### GetItemsLocations_SSrv
This sync public service provides the (current) world locations of items. The service can be used to determine the distance between the items and another location. It is typically used to determine the fuelNeed to transport items from one Supplier to another.

The service should have this format:

    function GetItemsLocations_SSrv(serviceData)
    --[[
        This sync public service provides the current world locations of different items in a Storage.

        Return value:
                                    - (table)
                success             - (boolean) whether the service executed successfully
                locations           - (table) with locations of the different items

        Parameters:
            serviceData             - (table) data about this service
                itemsLocator        - (URL) locating the items for which to get the location
                                        (the "base" component of the URL specifies the Storage that provides the items)
                                        (the "query" component of the URL specifies the items)
    --]]

        -- implementation

        -- end
        return {
            success     = true,
            locations   = locations,
        }
    end

### GetStorageLocation_SSrv
This sync public service provides the world location of a Storage.

The service should have this format:

_note: to be extended with full syntax including parameters and return values_     

### _StoreItemsFrom_ASrv_

_This service is considered for the future to make the Storage services more consistent with that of Suppliers. Possibly it will (partly) replace the current services `GetItemsIntoTurtle_ASrv` and `PutItemsFromTurtle_ASrv`. It is not yet implemented and also not a mandatory service for Storages (yet)._

This async service stores items from a [Supplier](Suppliers-and-Storages#supplier).

The service should have this format:

_note: to be extended with full syntax including parameters and return values_

### _NeedsTo_StoreItemsFrom_SSrv_
_This service is considered for the future to make the Storage services more consistent with that of Suppliers. It is not yet implemented and also not a mandatory service for Storages (yet)._

This sync service return the needs for a Storage to store specific items from a [Supplier](Suppliers-and-Storages#supplier).

The service should have this format:

_note: to be extended with full syntax including parameters and return values_

# Supplier and Storage Enterprises 

## Overview
These are the currently foreseen enterprises offering Supplier and Storage services:

| Enterprise             | Supplier | Storage |
| ---------------------  |:--------:|:-------:|
| `enterprise_factory`   | yes      | no      |
| _`enterprise_wood`_ *  | yes      | no      |
| _`enterprise_mining`_  | yes      | no      |
| `enterprise_shop`      | yes      | no      |
| _`enterprise_storage`_ | no       | yes     |
| `enterprise_turtle`    | yes      | yes     |
| _`enterprise_hole`_    | temp     | temp    |
| `enterprise_chests`    | yes      | yes     |
| _`enterprise_silo`_    | yes      | yes     |
| `enterprise_isp`       | yes      | yes     |

*: currently partly implemented in `enterprise_colonization`

note: the enterprises shown in _italic_ (e.g. _enterprise_mining_) are to be implemented.

## Generic usage
Some enterprises implement their services in terms of generic Supplier and Storage services:

* The `enterprise_isp` offers generic Supplier and Storage services by relaying them to the underlying Supplier or Storage based on the "base" component of a URL. In also offers the additional public services `TransferItemsFromTo_ASrv`, `NeedsTo_TransferItems_SSrv` and `AddItemsLocators_SSrv`.
* The `enterprise_shop` offers services for ordering items. It implements it's services by using services of other Suppliers. The `enterprise_shop` is itself a Supplier and could be seen as a generic Supplier.
* The `enterprise_storage` offers services for both storing and retrieving items. It implements it's services by using services of Storages and Suppliers . The `enterprise_storage` is itself a Storage (and Supplier) as well and could be seen as the generic enterprise for these types.
