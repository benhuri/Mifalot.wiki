# Iteration 1 - Checklist & Login template

## Iteration Goals
This iteration focuses on the administrative organization and infrastructure without product supply. The MVP contains Checklist & Login template:

* US6-8: Web user authentication - **Login page.**
* US9: Presence - **Presence page creation**
* US9: Presence - **Management members can view presence**
* US9: Presence - **Update attendance list**
* US10: Presence Checking - **Add presence features** 
* Personal information - **Page template**
* Experience (messages) - **Page template**
* Home page - **Page template**

## Team Roles
1. Scrum master - Dudi Hakakyan.
2. Product owner - Ben Huri.
3. Dev. Stakeholder - Kfir Cohen.
4. Architecture designer - Matan Ankona.
4. Team members - Matan Ankona, Kfir Cohen, Dudi Hakakyan, Ben Huri.


## Task Management

#### links to [issues](https://github.com/benhuri/Mifalot/milestone/1) and [boards](https://github.com/benhuri/Mifalot/projects/1)
#### Total Estimation
#### Screen shots

* Project Management Board - Iter1 - Start:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/MVP%20-%20Board.jpg)

* Project Management Board - Iter1 - Finish: **Not available yet - iteration still in progress.**

## Documentation

#### Manuals:
[User Manual](https://github.com/benhuri/Mifalot/wiki/User-Manual)<br/>
[Developers-Manual](https://github.com/benhuri/Mifalot/wiki/Developer-Manual)

## Deployment
[Mifalot-app](https://application-d2061.firebaseapp.com/)

#### Use the following details to connect and check our app:
* **User-name:** 1234
* **Password:** mifalot 



## Meeting Summaries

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

## Retrospective

### Process, Methods & Tools

## Next [Iter2: Report & Management](https://github.com/benhuri/Mifalot/wiki/Iter2:-Report-&-Management) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 2 - Report & Management:
* US12: Presence Report - **Pupil's history of attendance table**
* US11: Presence alert - **Message of missing pupil for few times in a row**
* User Management - **Add or remove users**

Moves from Iteration 1:

* US9: Presence - Management members can view presence
* US9: Presence - Update attendance list


| # |    User Story    |   Test description   |    Expected results   |
| - | ---------------- | ---------------------| --------------------- |
| 1 | Presence Alert | Do not perform the presence of an apprentice in two consecutive training sessions | Warning message for an apprentice who has not reached two consecutive training sessions |
| 2 | Presence Report | Pressing the "Reports of Apprentices" tab | Access to the presence history of each apprentice |