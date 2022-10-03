# To discuss 1-10-2022
Possible discussion topics:
## Bring G up-to-date on developments in last 1.5 month by R.
* basic approach used
>* keep CreateNewWorld/Settle working while generalizing and splitting of it's steps into general concepts/ code (enterprises etc)
>* try being precise in naming objects, variables, comments, etc
>* adapt and conform to [design decisions, guidelines, naming conventions and commenting conventions](Development-Guidelines-and-Decisions)
* lots of new tests (in lots of new test files `t_xxx` with `xxx` typically being that of an enterprise `enterprise_xxx`)
* URL's and URL types (see [decription on this wiki page](Uniform-Resource-Locators))
* `enterprise_factory` and [resolving recipe chains](Factory-resolving-recipe-chains) as an introduction to generic item handling services (i.e. the `Item Service Provider` enterprise `enterprise_isp`) (which also is a good example on the usage of URL's)
* [Suppliers, Storages and Producers](Suppliers,-Storages-and-Producers)
* new enterprises: `enterprise_turtle` and `enterprise_chests` (as examples of basic Suppliers and Storages and more)
* assignment `metaData` conditions extended to require (need) a specific turtle to execute the assignment/ task.
* new enterprise `enterprise_shop` (initial implementation)
* improvements to [`enterprise_projects`](enterprise_projects)
>* method StartProject_ASrv is now a proper service itself
>* rename definition signature elements
>* allow for indexing a field, i.e. to be able to use `aTable.aRecord` notation in a projectDefinition

## further strip `enterprise_colonization` and `role_settler` (RE)
* remove refueling
* remove forest code

## write `enterprise_energy` + adopt coreassignment (RE)
* implement method `refuelMe(smallestFuelNeededForAssignment)` 
>* in the implementation consider fuelLevels
* in assignment loop call refuelMe

## (re)write `enterprise_wood` to (RE)
* implement it as a Producer
* user proper convention of a Service arguments (see [Service function format](enterprise_projects#service-function-format))
* use URL's (see as examples `enterprise_construction` and `enterprise_factory` how this can be done)
* consider enterprise_birch_forest

## (re)write `enterprise_storage` to (GC)
* implement it as both a Supplier and Storage
* have it be a relay to (multiple) other (more basic) Suppliers and Storages (i.e. `enterprise_turtle`, `enterprise_chests` and `enterprise_storage_silo`)
* it should provide the publically available storages
* user proper convention of Service arguments
* use URL's

## (re)write `enterprise_storage_silo` to (GC)
* rename it to enterprise_silos
* make the enterprise similar to enterprise_chests in that it administers the silo's but doesn't own them (e.g. ownership of public silo's is in enterprise_storage)
* (possibly) implement it using chests of `enterprise_chests`
* if there are different silo types, maybe but them in a different file enterprise_silo_v1

## Further extend enterprise_projects
* current projects are sort of defined as executing a sequence of projects steps.
* we however likely also want to
>* make it mandatory for a project step to return `{success = true}` or `{success = false}`
>* optionally add steps in parallel
>* execute steps depending on certain conditions (`if xxx then yyy` (and also `else`?)
>* repetitions of steps (`for` and `while` loop?)
* solution ideas
>* transform current syntax into a "sequence" step + have additional syntax for parallel, conditions and repetitions
>* look into the broader topic of futures & promises and adopt such a syntax

## Other things to do
* see if we can make code less verbose, e.g. could we somehow combine function descriptions with input checks into one?
* write `enterprise_shop` in terms of URL's (both for locating Hosts as Items)
* extend coreassignment to handle metadata condition of a boolean function that take a table as input (R)
* consider putting every version of a factory site (v0->vN) in a seperate file enterprise_factory_site_v0 etc
* see all ToDo comments in code

# Discussed 11-8-2022

## Done:
* implement enterprise_projects (G+R)
* rewrite enterprise_colonization (settle part) using projects (R)
* rewrite enterprise_alchemist (R)
* implement enterprise_shop
