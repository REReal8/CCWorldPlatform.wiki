# To discuss 1-10-2022
Possible discussion topics:
* Bring G up-to-date on developments in last 1.5 month by R.
>* URL's and URL types
>* New enterprises: `enterprise_isp`, `enterprise_turtle` and `enterprise_chests`
* Extend enterprise_projects
>* current projects are sort of defined as executing a sequence of projects steps.
>* we however might also be able to
>>* optionally add steps in parallel
>>* execute steps depending on certain conditions ("if" xxx "then" yyy (and also "else"?)
>>* repetitions of steps ("for" loop? "while"?)
>* solution ideas
>>* transform current syntax into a "sequence" step + have additional syntax for parallel, conditions and repetitions
>>* look into the broader topic of futures & promises and adopt such a syntax

# Discussed 11-8-2022

## Done:
* implement enterprise_projects (G+R)
* rewrite enterprise_colonization (settle part) using projects (R)
* rewrite enterprise_alchemist (R)

## Things to do:
* extend coreassignment to handle metadata condition of a boolean function that take a table as input (R)
* rewrite enterprise_wood (G)
* implement enterprise_shop

## Remarks
* there is a difference between sync and async enterprise services
> * sync return a table
> * async need a callback that is called when async assignment is complete
