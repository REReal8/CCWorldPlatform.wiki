# What are enterprises, sites, assignments, tasks and roles?

Within CCWorldPlatform we use the concepts of , Job, Role and Task. This wiki intends to explain these concepts and how they are related.

## Enterpise
An enterprise offers services to other entities in the CCWorld.

A service can be
* providing information (e.g. how much torches are stored in the silo)
* doing things in the physical minecraft world (e.g. moving objects from one place to another)

The enterprise contains the logic for managing these services. A service is implemented by means of a api-function that returns an object and/ or by posting asynchronous Assignment(s). 

Examples of Enterprises:
* Storage Enterprise
* Wood Enterprise
* Alchemist Enterprise
* Construction Enterprise
* Transport Enterprise
* Energy Enterprise

## Site
A Site is a location on the minecraft map.

Typically a Site is used by an Enterprise.

Examples of Sites
* Silo (used by a Storage Enterprise)
* Forest (used by a Forest Enterprise)
* Alchemist Station (used by an Alchemist Enterprise)

## Assignment
An Assignment is something that needs to be done within the global (distributed) minecraft world.

An Assignment is a combination of these things:
* Meta information about the Assignment (e.g. time to be executed, location, energy usage) that can be used in assigning an Assignment to a Turtle.
* Task (Function + Arguments) to be executed.
* Callback function to be executed after completion of the Task.

Typically a service request within an Enterprise results in different things to be done in the minecraft world. The Enterprise posts an Assignment for each of these things to be done.

An Assignment could also be done without a Task, in that case it is only processing information.

## Task
A Task is a sequence of things that needs to be done in the physical minecraft world. A Task typically takes some time to execute.

Examples of Tasks
* Chop the Trees of a Forest
* Craft an Object
* Build a Pattern (Blueprint)
* Transport Goods from A to B.

A Task needs to be executed by a CC Turtle. A turtle can only execute one Task at a time.

A Task can also refer to an internal process in the turtle (e.g. "is the turtle at the end?").

## Role
A Role is a typical position played by a CC Turtle.

Depending on what needs to be done a Job has a different Role.

A more technical way to see a Role is that it is a file that groups a set of related Tasks in lua functions. Each of these functions needs to get it's data as an argument to the function, i.e. a Role does not have internal data.

Often a role belongs to a specific enterprise (like a forester belonging to a forest), but that is not necessary.

Depending on the role, a Turtle may require a certain tool.

Examples of Roles
* Silo Worker
* Forester
* Crafter
* Transporter
* Builder