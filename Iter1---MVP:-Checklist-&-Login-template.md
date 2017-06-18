# Iteration 1 - Checklist & Login template

## Table of Contents
* [Iteration Goals](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#iteration-goals)

* [Team Roles](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#team-roles)

* [Task Management](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#task-management)
  * [issues and boards](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#links-to-issues-and-boards)
  * [Total Estimation](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#total-estimation)
  * [Screen shots](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#screen-shots)

* [Cards & Diagrams](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#crc-cards-and-class-diagrams)

* [Points Summary](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#points-summary)

* [Documentation](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#documentation)

* [Code review](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#code-review)

* [Deployment](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#deployment)

* [Meeting summary](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#meeting-summary)

* [Retrospective](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#retrospective)
  * [End of Iteration](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#end-of-iterations-screen-shot)
  * [Iteration quality](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#iteration-quality)
    * [Design](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#design)
    * [Database And Functionality](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#database-and-functionality)
    * [Team Work](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#team-work)

* [Lecture Implementation](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#lecture-implementation)

* [Tools](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#process-methods--tools)

* [Risks treatment](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#risks-treatment)

* [Application screen shots](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#application-screen-shots)

* [Planning Of Iteration 2](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#next-iter2-report--management-planning)


## Iteration Goals
This iteration focuses on the administrative organization and infrastructure without product supply. The MVP contains Checklist & Login template:

* US6-8: Web user authentication - **Login page.**
* US9: Presence - **Presence page creation**
* US9: Presence - **Management members can view presence**
* US9: Presence - **Update attendance list**
* US10: Presence Checking - **Add presence features** 
* ~~Personal information - **Page template**~~ => The customer changed his mind and this page is not needed
* Experience (messages) - **Page template**
* Home page - **Page template**

## Team Roles
1. Scrum master - Dudi Hakakyan.
2. Product owner - Ben Huri.
3. Dev. Stakeholder - Kfir Cohen.
4. Architecture designer - Matan Ankona.
4. Team members - Matan Ankona, Kfir Cohen, Dudi Hakakyan, Ben Huri.

## Task Management

#### links to [issues](https://github.com/benhuri/Mifalot/milestone/2) and [boards](https://github.com/benhuri/Mifalot/projects/1)
#### Total Estimation

2 weeks

#### Screen shots

##### Project Management Board - Iter1 - Start:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/MVP%20-%20Board.jpg)

##### Project Management Board - Iter1 - End:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/after.jpg)

## CRC Cards And Class Diagrams
* Reference to CRC Cards and Class Diagram you can find [here](https://github.com/benhuri/Mifalot/wiki/SDS#crc-cards-and-class-diagrams)

## Points Summary

* Add an attendance list page - 10 points
* Deploy initial admin's setting page with basic working functionalities - 20 points
* Creating basic database tree - 20 points
* Save manually teams and pupils on database - 10 points
* Setting up the development environment - 10 points
 
Total : 70 points

## Meeting summary
At 16/5/17 we had a meeting with Tomer Halperin, the costumer.
We presented the app to Tomer and he was really excited.
He said that the interface is really easy to use, it look great and attractive, and that we really satisfied him.
There are some points that came after the meeting:
* Any user should be under a team, and not the opposite as we thought to do.
* Presence list report should be save with date, and the coach can send number of reports for every team, every date.
* Presence list report should include the pupil number summary.
* If it would be possible - Try to make 2 rooms for messages.
* Not every message would be a push message.

The goals achieved in this Iteration are:

* US6-8: Web user authentication - **Login page**
* US9: Presence - **Presence page creation**
* US10: Presence Checking - **Add presence features** 
* Personal information - **Page template**
* Experience (messages) - **Page template**
* Home page - **Page template**

During this Iteration we encountered difficulties in accessing to firebase database and therefore the following goals were transferred to the next iteration (iteration 2):

* US9: Presence - **Management members can view presence**
* US9: Presence - **Update attendance list**

## Code review
Usually, we are working on the code together.
At this iteration we had one day that we should work separately and one of the team mates (Ben) had a problem with his drop-down menu. Dudi find the problem and added a link to external libraries like bootstrap jquery.
Dudi could look at the commits and just found there the missing part after the Ben's code change, and he easily pointed on the problem and fixed it.
This is the link to the commit: https://github.com/benhuri/Mifalot/commit/7fb63933e0a7dd51e171486cb6befb8483f7b85c

## Documentation

#### Manuals:
[User Manual](https://github.com/benhuri/Mifalot/wiki/User-Manual)<br/>
[Developers-Manual](https://github.com/benhuri/Mifalot/wiki/Developer-Manual)

## Deployment
[Mifalot-app](https://application-d2061.firebaseapp.com/)

#### Use the following details to connect and check our app:
* **User-name:** guest@gmail.com
* **Password:** mifalot

## Retrospective
### End of Iteration's Screen shot:
As mentioned before, the screen shot can be found [here.](https://github.com/benhuri/Mifalot/wiki/Iter1---MVP:-Checklist-&-Login-template#project-management-board---iter1---end)

### Iteration quality
#### Design
The interface is attractive and easy to use, as mentioned by the customer.<br/>
The pages are responsively and fit either to a computer and to a smartphone.<br/>
We should fix some features in the attendance list, so it would fit 100% to the client's requirements.
 
#### Database And Functionality
We started to maintain our app's database, and inserted some data and made some tests for validation.<br/>
We had some small problems dealing with the data that stored in the database. We asked the practitioner for help, and we decided to delay it to the next iteration, so we could research for more materials.

#### Team Work
At the beginning we decided to work together on the whole iteration, but we found it very difficult.<br/>
To make the work easier, we decided to split the work to small tasks between the team's members. That work method improved the quality of the code and papers, and the efficiently of the work.

### Lecture implementation
At the attendance check list's page we implemented end-to-end function.
We have a database (firebase) and there we stored some team names and pupil names so we can check it really works.
Before a connection to the database, we imagined a fake database so we could test if the page works well.
We entered fictive team names and pupil names and we saw it works well, then we can continue to the next step - a real contention to the the database.
In the message section, we succeeded working with the database. After lots of reading and testings we succeeded to login with a default email that we stored in the database.
Now we also have the option to register to the app, and the next step would be creating an admin that would be able to approve users.


## Process, Methods & Tools

We use what we have learned in the course:
We use angular 2 as our develop environment: we work on a our personal computers and merge them with the code.
We have learned how to connect the database and how to work with this new environment and language.

## Risks treatment
1. Requirements changes by the client - We had some meetings. Tomer asked for some changes, we told him which are be available and which are not, so we asked him to be specific in the most important changes he need.
We summarize all the changes and really did the most relevant one in the short time we had.
2. Application load - Great work with good algorithms made us achieve a great preforms.
3. Lack of knowledge of developments software - Lots of reading on internet and talking with Yaacov really improve us and our knowledge with angular2. We become an experts.
4. Unfamiliarity with the development environment - Pretty the same as above.
5. Unsatisfied client - We talked to Tomer every week to be sure he likes the app. Tomer was really impressed and we become really close so we felt open to talk about every needs in the app.
6. Going off schedule - Great scheduling and lots of hours working on app would make us complete the app at the time.
7. Lower app performance as a result of operation updates - We still waiting to finish the app to see how we can deal with it, and if we need.       

## Application screen shots
- Registration page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-registration.jpeg)

- Login page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-login.jpeg)

- Loading animation:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-loading.jpeg)

- Home page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-home.jpeg)

- Presence page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-presence.jpeg)

- Attendance list page:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-attendance%20list.jpeg)

## Next [Iter2: Report & Management](https://github.com/benhuri/Mifalot/wiki/Iter2:-Report-&-Management) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 2 - Report & Management:
* US12: Presence Report - Pupil's history of attendance table
* US11: Presence alert - Message of missing pupil for few times in a row
* Pupils Management - Add or remove pupils

### Moved from Iteration 1:
* US9: Presence - Management members can view presence
* US9: Presence - Update attendance list