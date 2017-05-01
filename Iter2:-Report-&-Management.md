# Iteration 2 - Report & Management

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

* Project Management Board - Iter2 - Start:

![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Tasks_printScreen_Before.jpg)

* Project Management Board - Iter2 - Finish:
 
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

## Next [Iter3: Experiences](https://github.com/benhuri/Mifalot/wiki/Iter3:-Experiences) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 3 - Experiences:
* US1: Add experience - **Send messages ability**
* US2: Remove experience - **Remove messages ability**
* US3: Update experience - **Update messages ability**
* US4: Comment on experience - **Comment on messages ability**
* US5: Read experience - **Read messages ability**

### Test scenarios: 

| # |    User Story    |   Test description   |    Expected results   |
| - | ---------------- | ---------------------| --------------------- |
| 1 | Add Experience | Adding an experience from a specific workout | The experience will be added to other shared experiences |
| 2 | Add Experience | Access shared experiences **after** adding a new experience | The new experience will be found among other shared experiences |
| 3 | Add Experience | Access shared experiences **from different users** after adding a new experience | The user will be able to see the new experience among other shared experiences |
| 4 | Update Experience | Editing information of a user-shared experience | The edited information will be updated and saved |
| 5 | Update Experience | Editing information of **another** user-shared experience | Editing attempt will be blocked |
| 6 | Read Experience | Access to the pool of experiences and reading an experience | Reading the experience successfully |
| 7 | Comment On Experience | Enter the experience and add a comment | The comment will be successfully added to the rest of the experience responses |
| 8 | Comment On Experience | Enter the experience **after** a new comment was added | The new response will appear among the rest of the experience responses to all users |
| 9 | Remove Experience | Access to some experience and delete it | The experience no longer appears in the app |
| 10 | Remove Experience | Access to shared experiences from different users **after some experience was deleted** | The experience no longer appears in the app |
| 11 | Remove Experience | Access to some experience **of another user** and try to delete it | The deletion attempt will be rejected or the delete option will not appear |