# Project
A project is a pre-definded sequence of services (of an enterprise) that is executed by the enterprise_projects. 

# Project Usage
## Starting a project

    local callbackFunction = "aFile.A_Callback"  -- (string) a callback function
    local callbackData = { }                     -- (table) callback function data
    local serviceData = {
        projectDefinition = { },                 -- (table) project definition (see below)
        projectInputData = { },                  -- (table) project data
    }
    enterprise_projects.StartProject_ASrv(serviceData, callbackFunction, callbackData)

## Service function format
A sync service that is used in the projectDefinition should have this format:

    function ServiceFunction_SSrv(serviceData)
       -- This public sync service <description of what it does>
       --
       -- Parameters
       --    serviceData       - (table) data the service needs to execute
       --
       -- Return value:
       --                      - (table)
       --       success        - (boolean) whether the service was executed successfull
       --       <other values> - (?) optional other values

       -- implementation

       local serviceResults = {
           success = true,
           -- optional other return values
       }
       return serviceResults 
    end

An async service that is used in the projectDefinition should have this format:

    function ServiceFunction_ASrv(serviceData, callbackFunction, callbackData)
       -- This public async service <description of what it does>
       --
       -- Return value:
       --    nil
       --
       -- Async service return value (to callback):
       --                         - (table)
       --         success         - (boolean) whether the service was executed successfull
       --         <other values>  - (?) optional other values
       -- 
       -- Parameters
       --    serviceData          - (table) data the service needs to execute
       --    callback             - (string) name of function to call once the service is done
       --    callbackData         - (table) data to supply to callback function
       --

       -- implementation       
    end

where at some point the service should cause the call of

    local serviceResults = {
        success = true,
        -- optional other return values
    }
    callbackFunction(callbackData, serviceResults)

## Query function format
Queries can (will) be used in assignments _(hence consider moving this description elsewhere)_ to check a condition. They are a sync function that should take 1 table parameter and return true or false.

    function QueryFunction_QSrv(queryData)
       -- This public sync function answers the question if <description of what it does>
       --
       -- Parameters
       --    queryData- (table) data the query needs to answer the question
       --
       -- Return value:
       --    (boolean) wether the answer to the question is true or false

       -- implementation

       local serviceResults = {
           success = true,
       }
       return serviceResults -- (table)
    end

It is recommended that function name should reflect that it is a question, e.g.

    function IsThisAndThatSo_QSrv(queryData)

# Project Definition
## Syntax
A project is defined by the following semi-code

    projectDef = sequence

(currently a project can only consist of a sequence element)

with `sequence` defined by

    sequence      = { 
       steps      = { 
          step1, 
          ..., 
          stepN
       },
       returnData = { 
          dataEl1, 
          ...,
          dataElN
       },
    }
with `step` defined by

    { stepName = "...", async = [true|false], stepDataDef = {
       dataEl1,
       ...,
       dataElN
    }}
with `dataEl` defined by

    { keyDef = "...", sourceStepNr = n, sourceKeyDef = "..." },


Using [Wirth Syntax Notation](https://en.wikipedia.org/wiki/Wirth_syntax_notation) the syntax of a Project (Definition) is as follows


## Examples

    local projectBlueprints = {
        CreateNewWorld = {
            services = {
                { serviceName = "enterprise_colonization.PlanNewWorld", async = false, input = nil,                            output = "table met startLocation en siteData" },
                { serviceName = "enterprise_colonization.Settle",      async = true,  input = {
                    { keyName = "location",             valueSource = 1, sourceKey = "startLocation" },
                },                                                                                              output = "table met 1 key: basicSettlingDone" },
                { serviceName = "enterprise_storage.BuildSite",         async = true, input = {
                    { keyName = "siteData",             valueSource = 1, sourceKey = "siteData" },
                    { keyName = "settleSuccesfull",     valueSource = 2, sourceKey = "basicSettleingDone" },  -- forces to wait for step 2 before starting this one
                },                                                                                              output = "table met 1 key: storageBuildDone" },
                { serviceName = "enterprise_storage.NewSite",           async = true, input = {
                    { keyName = "siteData",             valueSource = 1, sourceKey = "siteData" },
                    { keyName = "BuidlSuccesfull",      valueSource = 3, sourceKey = "storageBuildDone" },  -- forces to wait for step 2 before starting this one
                },                                                                                              output = nil },
        },
            returnData = {
                { keyName = "storageData", valueSource = 1, sourceKey = "siteData" },
            }
        },
        BuildByBlueprint = {
            services = {
                { serviceName = "enterprise_construction.CalculateItemsNeeded", input = "projectData.blueprint", output = "table met 1 key: itemList"},
                { serviceName = "enterprise_store.OrderItems",                  input = "output 1 -> itemList", output = "table met 1 key: pickupLocation"},
                { serviceName = "enterprise_construction.BuildBlueprint",       input = {
                    storagedata =  "projectData.storageData",
                    blueprint =    "projectData.blueprint",
                    itemLocation = "output 2 -> pickupLocation"
                }, output = "nil"}
            },
            returnData = {""},
        },
        ExpandStorage = { -- not the best example. but intend is to be recursive (project using another project)
            services = {
                { serviceName = "enterprise_storage.GetStorageBlueprint",       input = "projecData.storageData", output = "table met 1 key: blueprint"},
                { serviceName = "enterprise_project.BuildByBlueprint",          input = "output 1 -> blueprint", output = "nil"},
            },
            returnData = {""},
        },
    }

# Other Examples

## project running data
    dht.projects.[projectid] = {
        currentStep = 2,
        outputs = {
            { startLocation = {}, siteData = {}}
        },
        blueprintName = "CreateNewWorld",
        projectId = "",
        callbackFunction = "", -- aan het einde, terug naar de aanvrager van dit project
        callbackData = {},
    }