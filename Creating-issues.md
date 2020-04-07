# What to include when creating an issue

_See at the bottom for an example issue._

* Title and ID that match the user story
* A detailed description (what this feature will do, who will use it, etc.)
* Issues it is related to
* Which epic it is part of
* Acceptance test
* Things that should **not** happen 
* Mockups to guide the developer
* Implementation details (when completed) 
* Estimate 
* Pertinent labels
* Sprint it will be delivered during (milestone)

# Developer backlog or regular backlog?
* User stories are what we will implement. For example, if someone’s working on outdoor directions, and they realize that they need to implement a search bar, they need to create a user story and link it to the corresponding epic. Issues related to implementation must be in the regular backlog. 

* Developer stories pertain to documentation. All developer stories are to be put in the developer backlog and have the documentation tag or research tag. 

# Epics
We have created epics based on the features that we will be implementing. 
* Launching the application
* Display campus plan
* Multilingual application
* Display outdoor directions from point A to point B
* Display indoor directions from point A to point B
* Google Calendar 
* Display the nearest facilities of interest

<hr />

# Example Issue

_**Description**_: (A short summary of what you are going to be doing for the required issue, is it coding / adding something new / Mixing two features together / refactoring...etc.)
Ex:
This will require the devs to create a working graph data structure from one of the following 3 structures:
* Edge List
* Adjaceny List
* Adjacency Matrix
Originally it was thought that possibly with a list of points we may be able to decipher them but upon re-thinking the task using a search method through the points to determine the fastest path will have to be used since the task is outside of google map's general API calls. Thus a graph must be made in order to be able to do a search through the points and to tell which are associated with which (edges)

_**Requirements**_: (Any link to previous issues required to be done) - use checkboxes
* Requirement 1 The following requires issue #??? to be completed
* Requirement 2 The following requires issue #??? to be completed

_**Acceptance Criteria / Tests**_: (What has to be working for this issue to be considered acceptable?) - use checkboxes
* Ex: vertices(): return an iterable collection of all the vertices of the graph
* Ex: Points should be retrievable from the graph through the vertices method

_**Accomplishments**_: (What does this issue bring to the table / allow us to move forward?) - use points
* Creates a data structure that can be used within the project for outdoor directions

*** Lastly don't forget to tag your issues with labels, estimates, assignees, epics, milestones and moving the issue to the corresponding pipelines and linking them to the appropriate pull requests when created.
Actual working Examples:
1. https://github.com/jaychenblue/scout-concordia/issues/138
2. https://github.com/jaychenblue/scout-concordia/issues/140