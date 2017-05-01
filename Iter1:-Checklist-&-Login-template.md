# Iteration 1 - Checklist & Login template

## Iteration Goals
The 'Mifalot' project will be develop by few rounds. The ZFR (Zero Feature Release), the first iteration, focuses on the administrative organization and infrastructure without product supply. The ZFR contains:

1. List of User Stories that are sorted by the customer needs and divided by rounds.
2. Exploring the necessary development tools: <br/> 
   * Display Prototype.<br/> 
   * Start using the version control system.<br/> 
   * Preliminary.
3. documentation.
4. The first round will be designed in the Scrum method.

## Team Roles
1. Scrum master - Dudi Hakakyan.
2. Product owner - Ben Huri.
3. Dev. Stakeholder - Kfir Cohen.
4. Architecture designer - Matan Ankona.
4. Team members - Matan Ankona, Kfir Cohen, Dudi Hakakyan, Ben Huri.


## Task Management

### Iteration 1 - Checklist & Login template:
* US6-8: Web user authentication - **Login page.**
* US9: Presence - **Presence page creation**
* US10: Presence Checking - **Add presence features** 

### Iteration 2 - Report & Management:
* US12: Presence Report - **Pupil's history of attendance table**
* US11: Presence alert - **Message of missing pupil for few times in a row**
* User Management - **Add or remove users**


### Iteration 3 - Experiences:
* US1: Add experience - **Send messages ability**
* US2: Remove experience - **Remove messages ability**
* US3: Update experience - **Update messages ability**
* US4: Comment on experience - **Comment on messages ability**
* US5: Read experience - **Read messages ability**

### Iteration 4 - Testing & Login logic:
* US6-8: Web user authentication - **Login logic.**
* Series of tests(in addition to the tests of every iteration) about the application, the server and the database.

#### links to [issues](https://github.com/benhuri/Mifalot/milestone/1) and [boards](https://github.com/benhuri/Mifalot/projects/1)
#### Total Estimation
#### Screen shots

* Project Management Board - Iter1 - Start:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Tasks_printScreen_Before.jpg)

* Project Management Board - Iter1 - Finish:
 
![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Tasks_printScreen_After.jpg)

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

## Retrospective

### Process, Methods & Tools

## Next [Iter2: Report & Management](https://github.com/benhuri/Mifalot/wiki/Iter2:-Report-&-Management) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 2 - Report & Management:
* US12: Presence Report - **Pupil's history of attendance table**
* US11: Presence alert - **Message of missing pupil for few times in a row**
* User Management - **Add or remove users**


### Test scenarios: 

| # |    User Story    |   Test description   |    Expected results   |
| - | ---------------- | ---------------------| --------------------- |
| 1 | Presence Alert | Do not perform the presence of an apprentice in two consecutive training sessions | Warning message for an apprentice who has not reached two consecutive training sessions |
| 2 | Presence Report | Pressing the "Reports of Apprentices" tab | Access to the presence history of each apprentice |