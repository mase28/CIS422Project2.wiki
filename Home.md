# Project Development Logs

## November 4th - Decide on Project
Pick from project Ideas:
* Audio Plugin
* Cybersecurity Project?
* Schedule Builder
* Python Data Webscraper/Visualizer

Decided on Schedule Optimizer (Schedule Builder)

## November 5th - Divide up roles
* Ani - Project Manager/Documentation Dude  -  Working on Backend
* Mason - Project Architect/Repo Master  -  Working on Backend
* Mapuana - Build Master/ Backup for Architect  -  Working on Frontend

By following monday:
Sketch out the basic classes and structure for the project.
Decide some ways to work out priority and orderings of assignments.
Get some basic scaffolding for the front end.

## November 9th - Review Progress
Some light work done, basic schedule build methods and priority functions built. Outlines of the schedule class have also been created. Reviewed the basic outline of the front end.

Continue to try to come up with more efficient priority weightings.


## November 11th - Updated Plans
Decide to add preference options for the user so they can customize the outputted schedule. Initial idea was the schedule indicates a range of times to work on a project, now instead the schedule will block off specific chunks of time for every assignment.


## November 13th -  Connecting Frontend to Backend
We hashed out what exactly the user will decide on the front end (Adding Assignments, Sleep Times, Break Times) and what info about the assignment we will need (Name, due date, estimated time to complete, percent of grade, personal priority score and notes). The schedule structure will be modified from a list of lists to a dictionary of dictionaries to smooth implementation of add_break and add_assignment methods. 


## November 18th - Presentation Discussion
Focusing on the presentation we have to give in class on the 19th.
### Goals:
* Finish main file and methods for schedule class
* Get Frontend to retrieve data from user and send that data to the backend
* Expand arsenal of priority functions to reflect user study habits
* Add multiple ways to fill schedule based on priority rather than just the one standard method
* Adjust class structure to improve synergy between schedule methods, and matrix-fill/priority functions

## November 21st - Finishing Touches
Main File finished  
So far we have:  
* Main file and schedule class completed including adding assignments, breaks and sleep, prioritization based on due date, and create_calendar method which outputs the schedule to an html file and formatted appropriately.
* Updated priority functions improve options but mess with the structure a little bit *needs fixing*

## November 23rd - Day Before
Basic tests seem to work. 
Issues:  
* Datetime issues (date represented as weekday and time in schedule class and datetime object in priority functions)
* adding flags to detect preferences and output schedule accordingly
* military time or regular time?

## November 24th - Final Day
Testing