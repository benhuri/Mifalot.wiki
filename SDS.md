# SDS - Software Design Specification

## Introduction Document Goals
According to the use cases and the user stories that were described in the SRS pagee, we will build a guideline scheme for the project. This Document will describe the system architecture.

#### The goal of the design page is:
 * Preparation for the realization of our product.
 * Helps us to split the tasks of the implementation between the team members.
 * Checking the correctness of the software's design.
 * Saving complicated code.
 * Realizing preparation clearly code
 * Focus on the developments in advance, before we start coding.

In this document there are several diagrams: Deployment diagram, CRC Cards, Class diagram and sequence diagrams.

### Capabilities:

|       | Main ability      | Description    | Risks                                                           |
|-------|-------------------|----------------|-----------------------------------------------------------------|
|1|Attendance list|User(coach) can edit an attendance list and send it to his managers. |High|
|2|Alert system|The system would alert the relevant user while one of the pupils was missing 2 training or more. |High|
|3|Sign-in|Users can sign in to the app with their ID and a password they chose.|High|
|4|Connection to "Mifalot" database|Connect to "Mifalot" database and get relevant data.|High|
|5|Distribution|Using "Firebase" as our main distribution platform. |High|
|6|Push notifications|User(management member and/or coach) can send push notifications.|Medium|
|7|Erase profile (admin)|Admin can delete a user who left the organisation.|Medium|
|8|Media messages|User can upload pictures and videos and attach them to a message. |Medium|
|9|Forgot password|User can retrieve his password if he forgot it.|Medium|
|10|Read messages|User can read messages.|Medium|
|11|Delete or edit messages|User can delete or edit messages.|Low|
|12|Statistics|The system will provide statistics such as how many messages were sent by a user.|Low|


### Main Product Features & Capabilities

## Related Documentation
- [Risk Management](./inception#risk-management)
- [[user manual]]
- [[sds]]
- [[SDS Review Summary]]

## UML Modeling
(Each diagram should come with a description section, discussing the various considerations leading to the suggested design)

### Deployment Diagrams

### CRC Cards & Class Diagrams

### Behaviour : Sequence and/or State Diagrams

### Persistence

### Non-functional Requirements
 * The server will withstand the load.
 * The web-app should work with all browsers (Especially Chrome, Explorer, Firefox, Opera, Safari and other android browsers).  
 * User verification will be verify by ID and password.
 * The password will be Encrypted by using MD5.
 * The database should be big and quick enough (depends on Mifalot DB).
 * Simple and clear user interface.
 * The application usage will be completely free. 

## Risk management:
|  #  | Risk    | Probability <br/> (P) | Severity <br/> (S) | Weight <br/> (P*S)  | Preventive response  | Treatment if occurred              |
| ---- |----- |:----------:|:----------:|:---------:|:---------:|:--------------------------------- |
| 1 | Application load | 2 | 3 | 6 | Periodic tests to demonstrate load | Server expansion |
| 2 | Going off schedule | 1 | 3 | 3 | 1. Correct and reasonable divide of the project to the team members <br/> 2. Well defined goal assignment  | Release app beta version, with minimal functionality until everything would be completed |
| 3 | Unsatisfied client | 2 | 5 | 10 | 1. Make appointments every few weeks <br/> 2. Create prototype at every meeting |
| 4 | Requirements changes by the client | 5 | 4 | 20 | Modular programming with a lot of components | 
| 5 | Lack of knowledge of developments software | 3 | 5 | 15 | 1. Picking the right developments crew and make previous preparation <br/> 2. Reading online materials and consultations with experienced people |
| 6 | Unfamiliarity with the development environment | 3 | 3 | 9 | Reading online materials and consultations with experienced people |
| 7 | Lower app performance as a result of operation updates | 2 | 3 | 6 | Pushing updates to the application and code improvement 



#### Security

### Initial Test Plan
This is an initial test plan. This plan will be change through the development process.
 * Accessing from different browsers.
 * Opening dummy accounts and check the behavior.
 * Editing the profile in different sorts of data.
 * Add and remove pupils from the trainer lists.
 * Try to access different teams pupil's data.
 * Check the availability of push notifications by sending massages and attendance form submit.

### Wireframes