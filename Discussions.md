# To discuss 1-10-2022
Possible discussion topics:
## Bring G up-to-date on developments in last 1.5 month by R.
* lots of new tests (in lots of new test files `t_xxx` with `xxx` typically being that of an enterprise `enterprise_xxx`)
* URL's and URL types (see [decription on this wiki page](Uniform-Resource-Locators))
* [resolving recipe chains](Factory-resolving-recipe-chains) as an introduction to generic item handling services (i.e. the `Item Service Provider` enterprise `enterprise_isp`) (which also is a good example on the usage of URL's)
* [Item Hosts](Item-Hosts:-Item-Source-and-Item-Store-and-Item-Producer), i.e. Item Source, Item Store and Item Producer
* Additional new enterprises: `enterprise_turtle` and `enterprise_chests` (as examples of basic `Item Service Hosts` (ISH's) and more)
* assignment `metaData` conditions extended to require (need) a specific turtle to execute the assignment/ task.
* design decisions/ guidelines & naming conventions
* commenting conventions
* improvements to enterprise_projects
>* method StartProject_ASrv is now a proper service itself
>* provisions for getting and setting fields
* `enterprise_shop` (initial implementation)

## Further extend enterprise_projects
* current projects are sort of defined as executing a sequence of projects steps.
* we however might also be able to
>* make it mandatory for a project step to return `{success = true}` or `{success = false}`
>* allow for indexing a table, i.e. to be able to use `aTable.aRecord` notation in a projectDefinition
>* optionally add steps in parallel
>* execute steps depending on certain conditions ("if" xxx "then" yyy (and also "else"?)
>* repetitions of steps ("for" loop? "while"?)
* solution ideas
>* transform current syntax into a "sequence" step + have additional syntax for parallel, conditions and repetitions
>* look into the broader topic of futures & promises and adopt such a syntax

## (re)write `enterprise_storage` to 
* user proper convention of a Service arguments (see [Service function format](enterprise_projects#service-function-format))
* use URL's (see as examples `enterprise_construction` and `enterprise_factory` how this can be done)
* possibly use `enterprise_chests`

## (re)write `enterprise_wood` to
* user proper convention of a Service arguments
* use URL's

## write `enterprise_shop` in terms of URL's (both for locating Hosts as Items)

# Discussed 11-8-2022

## Done:
* implement enterprise_projects (G+R)
* rewrite enterprise_colonization (settle part) using projects (R)
* rewrite enterprise_alchemist (R)
* implement enterprise_shop

## Things to do:
* extend coreassignment to handle metadata condition of a boolean function that take a table as input (R)
* rewrite enterprise_wood (G)
