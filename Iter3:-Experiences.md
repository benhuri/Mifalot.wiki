# Iteration 3 - Experiences

## Iteration Goals
The 'Mifalot' project will be develop by few rounds. Iteration 3 would focus on messages.
We would like to enable few things:

1. Let users talk in between in them in chat rooms
2. Let users add new rooms so they can talk there on specific things.
3. Let users delete irrelevant rooms.

* US1: Add experience - **Send messages ability**
* US2: Remove experience - **Remove messages ability**
* US3: Update experience - **Update messages ability**
* US4: Comment on experience - **Comment on messages ability**
* US5: Read experience - **Read messages ability**

## Team Roles
1. Scrum master - Dudi Hakakyan.
2. Product owner - Ben Huri.
3. Dev. Stakeholder - Kfir Cohen.
4. Architecture designer - Matan Ankona.
4. Team members - Matan Ankona, Kfir Cohen, Dudi Hakakyan, Ben Huri.


## Task Management


#### links to [issues](https://github.com/benhuri/Mifalot/milestone/4) and [boards](https://github.com/benhuri/Mifalot/projects/1)
#### Total Estimation
2 Weeks.
#### Screen shots

* Project Management Board - Iter3 - Start:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/iter3_Before.jpg)

* Project Management Board - Iter3 - Finish:
 
![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/iter3_After.jpg)

## Documentation

#### Manuals:
[User Manual](https://github.com/benhuri/Mifalot/wiki/User-Manual)<br/>
[Developers-Manual](https://github.com/benhuri/Mifalot/wiki/Developer-Manual)

## Deployment
[Mifalot-app](https://application-d2061.firebaseapp.com/)

#### Use the following details to connect and check our app:
* **User-name:** guest@gmail.com
* **Password:** mifalot

 

## Points Summary

* Add an presence list page - 10 points
* Get data from database - 20 points
* Show presence list to all authorized users - 15 points
* Update to relevant teams and pupils - 10 points
 
Total : 55 points

## Meeting summary
At 30/5/17 we had a meeting with Tomer Halperin, the costumer.
We presented the app (after the changes he asked for 2 weeks ago) to Tomer and he was really excited.
He said that the interface is really easy to use, it look great and attractive, and that we really satisfied him.
He also said that the changes he asked for are looking great now...
There are some points that came after the meeting the previous meeting, we show it to Tomer so he could say if it's ok now:
* Any user should be under a team, and not the opposite as we thought to do - Done at database.
* Presence list report should be save with date, and the coach can send number of reports for every team, every date - Done, we are still talking about several reports at one date.
* Presence list report should include the pupil number summary - Isn't possible for now, we would try to change it at the next iteration.
* If it would be possible - Try to make 2 rooms for messages - Done, even more than 2 rooms.
* Not every message would be a push message - Still working on it.

Tomer also asked for monthly report with all the presence lists at this week - We told him it wouldn't be possible at the short time we have.

The goals achieved in this Iteration are:
* US12: Presence Report - **Pupil's history of attendance table**
* US11: Presence alert - **Message of missing pupil for few times in a row**
* User Management - **Add or remove users**

Moved from Iteration 1:
* US9: Presence - **Management members can view presence**
* US9: Presence - **Update attendance list**


## Retrospective
### End of Iteration's Screen shot:
As mentioned before, the screen shot can be found [here.](https://github.com/benhuri/Mifalot/wiki/Iter2:-Report-&-Management#screen-shots)

### Iteration quality
#### Design
The interface is attractive and easy to use, as mentioned by the customer.<br/>
The pages are responsively and fit either to a computer and to a smartphone.<br/>
All the pages are done now at the design perspective.
 
#### Database And Functionality
We learned how to work with the database and now all the fake database was omitted, and we inserted the real database.<br/>
We checked that the database is really working by insert manually teams and pupils.
After we connected all database by functions - We are going to insert all the real teams and pupils to the database.

#### Team Work
We took a whole one week to work together on the app and the functionalities and we found it really effective and productive.<br/>
We helped each other, and we split to 2 groups, onr group on design and the second on connection to database with functions.

### Lecture implementation

There few things we have learned at the lecture, for example:
Lecture 5 - Evaluation and planning, we have talked on few things that assisted us in this iteration:
Presenting main scenario that the client could use and responding to: at our project, the evaluation we got was necessary and effective over the project.
We have learned that in assignments, open wiki page and explaining about the main scenario we have done: this idea helped us to organize the main scenarios and realize them better.
In addition, to realize the continuation of the activity and decide what are the actions that we are going to take if we won't make it to the all the requirements- what would be the new work rhythm and which of the requirements we could give up in case of need.


## Process, Methods & Tools

We use what we have learned in the course:
We use angular 2 as our develop environment: we work on a our personal computers and merge them with the code.
We have learned how to connect the database and how to work with this new environment and language.


## Next [Iter4: Testing & Login logic](https://github.com/benhuri/Mifalot/wiki/Iter4:-Testing-&-Login-logic) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 4 - Testing & Login logic:
* US6-8: Web user authentication - **Login logic.**
* Series of tests(in addition to the tests of every iteration) about the application, the server and the database.
