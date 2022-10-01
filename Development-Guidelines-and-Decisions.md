# design decisions

* `enterprise`'s should not access turtle code directly, but always via another `enterprise`, a `site` or a `role` (possible exception `enterprise_turtle`)
* ...

# guidelines

# naming and commenting conventions

* see [this page](enterprise_projects) for naming conventions of services and functions (that can be used from a project)
* URL & locators
>* the variable name of a URL should end with `locator`
>* a URL locating items should end with `itemsLocator`
