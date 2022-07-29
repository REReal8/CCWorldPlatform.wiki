# What are Enterprises, Sites, Assignments, Tasks and roles?

Within CCWorldPlatform we use the concepts of Enterprise, Assignment, Site, Task and Role. This wiki intends to explain these concepts and how they are related.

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

Note there is only one instance of each of these Enterprises. Every Enterprise can have 0, 1 of more Sites.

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
* Meta information about the Assignment (e.g. time to be executed, location, energy usage, tool needed) that can be used in assigning an Assignment to a Turtle.
* Task (Function + Arguments) to be executed.
* Callback function to be executed after completion of the Task.

Typically a service request within an Enterprise results in different things to be done in the minecraft world. The Enterprise posts an Assignment for each of these things to be done.

## Task
A Task is a sequence of things that needs to be done (i.e. moving, rotating, placing etc) without interruption in the physical minecraft world. A Task typically takes some time to execute.

Examples of Tasks
* Chop the Trees of a Forest
* Crafting an Object
* Fill the furnace with Object's
* Build a Pattern (Blueprint)
* Transport items from A to B.

A Task needs to be executed by a Turtle. A Turtle can only execute one Task at a time.

## Role
A Role is a source code File that groups a set of related Tasks in lua functions. Each of these functions needs to get it's data as an argument to the function, i.e. a Role does not have internal data.

Often a Role has a close connection to a specific Enterprise (like a forester belonging to a Wood Enterprise), but that is not necessary.

Examples of Roles
* Silo Worker
* Forester
* Alchemist
* Transporter
* Builder