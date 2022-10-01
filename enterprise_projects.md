# Project
A project is a pre-definded sequence of services (of an enterprise) that is executed by the enterprise_projects. 

# Project Usage
## Starting a project

    local callback = "aFile.A_Callback"          -- (string) a callback function
    local callbackData = { }                     -- (table) callback function data
    local serviceData = {
        projectDef = { },                        -- (table) project definition (see below)
        projectData = { },                       -- (table) project data
    }
    enterprise_projects.StartProject_ASrv(serviceData, callbackFunction, callbackData)

## Service function format

### Sync services
A sync service that is used in the projectDefinition should have this format:

    function ServiceFunction_SSrv(serviceData)
       -- This public sync service <description of what it does>
       --
       -- Parameters
       --    serviceData       - (table) data the service needs to execute
       --
       -- Return value:
       --                      - (table)
       --       success        - (boolean) whether the service was executed successfully
       --       <other values> - (?) optional other values

       -- implementation

       local serviceResults = {
           success = true,
           -- optional other return values
       }
       return serviceResults 
    end

### Async services
An async service that is used in the projectDefinition should have this format:

    function ServiceFunction_ASrv(serviceData, callbackFunction, callbackData)
       -- This public async service <description of what it does>
       --
       -- Return value:
       --    nil
       --
       -- Async service return value (to callback):
       --                         - (table)
       --         success         - (boolean) whether the service was executed successfully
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

### Query services
Queries can (will) be used in assignments _(hence consider moving this description elsewhere)_ to check a condition. They are a sync services that should take 1 table parameter and return true or false.

    function QueryFunction_QSrv(queryData)
       -- This public sync function answers the question if <description of what it does>
       --
       -- Parameters
       --    queryData- (table) data the query needs to answer the question
       --
       -- Return value:
       --    (boolean) whether the answer to the question is true or false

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
with each `step` defined by

    { stepName = "...", async = [true|false], stepDataDef = {
       dataEl1,
       ...,
       dataElN
    }}
with each `dataEl` defined by

    { keyDef = "...", valueSource = n, keyDefSource = "..." },
