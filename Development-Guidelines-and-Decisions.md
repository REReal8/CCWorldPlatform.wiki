# Design decisions

* `enterprise`'s should not access turtle code directly, but always via another `enterprise`, a `site` or a `role` (possible exception `enterprise_turtle`)
* ...

# Guidelines

# Naming and commenting conventions

* see [this page](enterprise_projects) for naming conventions of services and functions (that can be used from a project)
* URL & locators
>* the variable name of a URL should end with `locator`
>* a URL locating items should end with `itemsLocator`

# Assumptions
* All turtles are connected to each other
* All turtles have left a wireless modem
* Turtles cannot harvest enderpearls, modems needs to be supplied by start
* We start single Turtle, but we aim for having multiple turtles.