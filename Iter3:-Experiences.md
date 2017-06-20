# Iteration 3 - Experiences

## Table of Contents
* [Iteration Goals](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#iteration-goals)

* [Team Roles](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#team-roles)

* [Task Management](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#task-management)
  * [issues and boards](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#links-to-issues-and-boards)
  * [Total Estimation](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#total-estimation)
  * [Screen shots](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#screen-shots)

* [Cards & Diagrams](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#crc-cards-and-class-diagrams)

* [Documentation](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#documentation)

* [Code review](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#code-review)

* [Deployment](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#deployment)

* [Points Summary](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#points-summary)

* [Meeting summary](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#meeting-summary)

* [Retrospective](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#retrospective)
  * [End of Iteration](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#end-of-iterations-screen-shot)
  * [Iteration quality](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#iteration-quality)
    * [Design](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#design)
    * [Database And Functionality](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#database-and-functionality)
    * [Team Work](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#team-work)

* [Lecture Implementation](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#lecture-implementation)

* [Tools](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#process-methods--tools)

* [Risks treatment](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#risks-treatment)

* [Application screen shots](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#application-screen-shots)

* [Planning Of Iteration 4](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#next-iter4-testing--login-logic-planning)

## Iteration Goals
The 'Mifalot' project will be develop by few rounds. Iteration 3 would focus on messages.
We would like to enable few things:

1. Let users talk in between in them in chat rooms
2. Let users add new rooms so they can talk there on specific things.
3. Let users delete irrelevant rooms.
4. Add users management tool.
5. Add an option to confirm or cancel users' requests.
6. Add "Forgot my password" option.

* US1: Add experience - **Send messages ability**
* US2: Remove experience - **Remove messages ability**
* US3: Update experience - **Update messages ability**
* US4: Comment on experience - **Comment on messages ability**
* US5: Read experience - **Read messages ability**
* Users Management - **Confirm or cancel users' requests**

## Team Roles
1. Scrum master - Dudi Hakakyan.
2. Product owner - Ben Huri.
3. Dev. Stakeholder - Kfir Cohen.
4. Architecture designer - Matan Ankona.
5. Team members - Matan Ankona, Kfir Cohen, Dudi Hakakyan, Ben Huri.


## Task Management


#### links to [issues](https://github.com/benhuri/Mifalot/milestone/4) and [boards](https://github.com/benhuri/Mifalot/projects/1)
#### Total Estimation
2 Weeks.
#### Screen shots

* Project Management Board - Iter3 - Start:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/iter4_Before.jpg)

* Project Management Board - Iter3 - Finish:
 
![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/iter4_After.jpg)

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

* Add messages button - 5 points
* Add chat option - 10 points
* Store messages data on DB - 15 points
* Get messages from data - 15 points
* Add option to add and delete chat rooms - 30 points
* Confirm/cancel users' requests - 20 points
 
Total : 95 points

## Meeting summary
We had a telephonic meeting this time due to the upcoming global meeting that we have soon.
Tomer was really satisfied from the app.
He said that the messages look great and it's really easy to use.  
We told him that the push massages aren't working 100% for cellphones but it's working great with any browser.
Tomer also asked for searching option on the message section, so we added it.
Tomer was really satisfied about our changes and said he really appreciate it.
At the end Tomer said he want to arrange a meeting with all the management members of Mifalot, and said we would book this meeting in the next iteration.
We also changed the option of blocking user to confirm or cancel users' requests due to Tomer's request.
Tomer asked at the end of the meeting for an option of "Forgot my password", so we did it and we checked and saw it works great.   

The goals achieved in this Iteration are:
* US1: Add experience - **Send messages ability**
* US2: Remove experience - **Remove messages ability**
* US3: Update experience - **Update messages ability**
* US4: Comment on experience - **Comment on messages ability**
* US5: Read experience - **Read messages ability**
* Users Management - **Confirm or cancel users' requests**


## Retrospective
### End of Iteration's Screen shot:
As mentioned before, the screen shot can be found [here.](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences#screen-shots)

### Iteration quality
#### Design
The messages section is easy to use and looks great.<br/>
The total structure is attractive and modernistic as we want. <br/>
The interface is attractive and easy to use, as mentioned by the customer.<br/>
The pages are responsively and fit either to a computer and to a smartphone.<br/>
All the pages are done now at the design perspective.
 
#### Database And Functionality
We learned how to work with the database and now all the fake database was omitted, and we inserted the real database.<br/>
We checked that the database is really working by insert manually messages.
All the written messages are going to the DB and we can pull them by easy functions. 

#### Team Work
The messages sections took us around 2 weeks and we should split again to 2 groups.<br/>
One group was working on the design and the second on the functionality and DB.
We took a whole one week to work together on the app and the functionalities and we found it really effective and productive.<br/>

### Lecture implementation

The main lecture content we implemented this iteration is the how to work together from differnt computers and how to prevent problems. 

During the course, we learned about configuration control and how to handle the code. Because we work as a group, each one of us update the code through his computer, and we had to learn to manage and prevent work related conflict issues.
The things we have learned have helped us and we are properly managing our code in git.


## Process, Methods & Tools

The main tool we got this iteration is how to manage a DB.
We have learned how to write right methods to manage it, and how to prevent issues.
The DB process was really great and we achieved our goal at the best way.

## Application screen shots
- Messages page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-messages.jpg)

- Chat room:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-chat.jpg)

- Create chat room:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-createChat.jpg)

- Edit chat room name:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-editMessage.jpg)

- Remove chat room:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-deleteMessage.jpg)

- Admin home page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-homeAdmin.jpg)

- User management page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-userManagement.jpg)

- Block user page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-block.jpg)

- Block user:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-blockUser.jpg)

- User confirm page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-userConfirm.jpg)

- Confirm coach:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-coach.jpg)

- Confirm management:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-management.jpg)

- Block user:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-userConfirmBlock.jpg)

## Next [Iter4: Testing & Login logic](https://github.com/benhuri/Mifalot/wiki/Iter4:-Testing-&-Login-logic) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 4 - Testing & Login logic:
* US6-8: Web user authentication - **Login logic.**
* Series of tests(in addition to the tests of every iteration) about the application, the server and the database.
