# Iteration 0 - Zero Feature Release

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

* Before: 
![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Tasks_printScreen_Before.jpg)

* After: 
![](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Tasks_printScreen_After.jpg)
## Documentation
#### Manuals:
[User Manual](https://github.com/benhuri/Mifalot/wiki/User-Manual)<br/>
[Developers-Manual](https://github.com/benhuri/Mifalot/wiki/Developer-Manual)

## Deployment
[Mifalot-app](https://application-d2061.firebaseapp.com/)

#### Use the following details to connect and check our app:
* user-name: 1234
* password: mifalot 

## Meeting Summaries

## Retrospective

### Process, Methods & Tools

## Next [Iter1: Checklist & Login template](https://github.com/benhuri/Mifalot/wiki/Iter1-Checklist-&-Login) Planning

In the next iteration, the following functionality will be finished:
 
### Iteration 1 - Checklist & Login template:
* US6-8: Web user authentication - **Login page.**
* US9: Presence - **Presence page creation**
* US10: Presence Checking - **Add presence features** 


### Test scenarios: 

| # |    User Story    |   Test description   |    Expected results   |
| - | ---------------- | ---------------------| --------------------- |
| 1 |  Web user authentication | Perform login attempts with **correct** user information | Login successfully to the system |
| 2 |  Web user authentication | Perform login attempts with **incorrect** user information | Failed to connect to the system and displayed an appropriate error message |
| 3 | Presence | Pressing the save presence button | Pressing the save presence button will save the information for the pupils |
| 4 | Presence Checking | **Checking** the apprentice presence check box | Checking in the presence check box saves the information about the presence of the apprentice |
| 5 | Presence Checking | **Unchecking** the apprentice presence check box after it was accidentally checked | Unchecking in the presence check box updates the information about the presence of the apprentice |