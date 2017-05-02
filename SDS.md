# SDS - Software Design Specification

## Table of Contents
* [Introduction Document Goals](https://github.com/benhuri/Mifalot/wiki/SDS#introduction-document-goals)
  * [Main Goals](https://github.com/benhuri/Mifalot/wiki/SDS#the-main-goals-of-the-design-page-are)
  * [Main Product Features & Capabilities](https://github.com/benhuri/Mifalot/wiki/SDS#main-product-features-and-capabilities)

* [Related Documentation](https://github.com/benhuri/Mifalot/wiki/SDS#related-documentation)

* [UML Modeling](https://github.com/benhuri/Mifalot/wiki/SDS#uml-modeling)
  * [Deployment Diagrams](https://github.com/benhuri/Mifalot/wiki/SDS#deployment-diagrams)
  * [CRC Cards & Class Diagrams](https://github.com/benhuri/Mifalot/wiki/SDS#crc-cards-and-class-diagrams)
  * [Behaviour](https://github.com/benhuri/Mifalot/wiki/SDS#behaviour)
  * [Persistence](https://github.com/benhuri/Mifalot/wiki/SDS#persistence)
  * [Non-functional Requirements](https://github.com/benhuri/Mifalot/wiki/SDS#non-functional-requirements)

* [Risk Management](https://github.com/benhuri/Mifalot/wiki/SDS#risk-management)
  * [Main risk treatment](https://github.com/benhuri/Mifalot/wiki/SDS#main-risk-treatment)
  * [Security](https://github.com/benhuri/Mifalot/wiki/SDS#security)

* [Initial Test Plan](https://github.com/benhuri/Mifalot/wiki/SDS#initial-test-plan)


## Introduction Document Goals
According to the use cases and the user stories that were described in the SRS pagee, we will build a guideline scheme for the project. This Document will describe the system architecture.

#### The main goals of the design page are:
 * Preparation for the realization of our product.
 * Helps us to split the tasks of the implementation between the team members.
 * Checking the correctness of the software's design.
 * Saving complicated code.
 * Realizing preparation clearly code
 * Focus on the developments in advance, before we start coding.

In this document there are several diagrams: Deployment diagram, CRC Cards, Class diagram and sequence diagrams.

### Main Product Features And Capabilities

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

## Related Documentation
- [Risk Management](https://github.com/benhuri/Mifalot/wiki/Project-inception#risk-management)
- [User Manual](https://github.com/benhuri/Mifalot/wiki/User-Manual)
- [SDS](https://github.com/benhuri/Mifalot/wiki/SDS)
- [SDS Review Summary](https://github.com/benhuri/Mifalot/issues/25)

## UML Modeling

### Deployment Diagrams
The following diagram contains the components that are used in the application, and the type of the interfaces between them.

* The user is a coach or a management member.
* The application is visited manually by the user - directly from the browser(or by pressing on the mobile application).
* The client side is implemented by angular 2.
* The server side is implemented by Json.
* The DB is noSQL DB, implemented by Json and contains Users data, attendance of pupils and massages that added by the users.

![Deployment diagram](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Mifalot%20-%20Deployment%20Diagrams.jpg)

### CRC Cards And Class Diagrams
- CRC Cards:<br/>
The following CRC cards contain the main classes of the application: Coach, Management member, Attendance list, Message, and Reports.<br/>
These classes are implement the most of the requirements and many methods.<br/>

**Coach:** 

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows his id | |
| knows his name | |
| knows all the managed teams| |
| (does) presence checking | Attendance list |
| (does) add experience | Message |
| (does) remove experience | Message |
| (does) update experience | Message |

**Management member:**

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows his id | |
| knows his name | |
| (does) send push message | Message |
| (does) presence report | Reports |
| (does) presence alert | |
| (does) presence viewing | |

**Attendance list:**

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows his type | |
| (does) save data | |
| (does) sort attendance list | |
| (does) watch attendance list| |
| (does) edit attendance list| |

**Message:**

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| (does) write message | |
| (does) remove message | |
| (does) edit message | |
| (does) read message | |

**Reports:**

| Responsibilities | Collaborators |
| ---------------- | ------------- |
| knows is table | |
| (does) sort reports| |
<br/>

- Class diagrams:

This diagram is represent the function and attributes of the classes that needs to be in the application, and the relations between them.

![Class diagrams](https://github.com/benhuri/Mifalot/blob/master/Docs/images/Mifalot-CRC%20Cards%20%26%20Class%20-%20Diagrams.jpg)

### Behaviour 
The following sequence diagrams show the interaction between different parts of the system while performing some functionalities.

- **Login System:**<br/>
The following diagram shows the interaction between the user, the login screen and the DB, while performing login/logout.

![Sequence diagrams](https://github.com/benhuri/Mifalot/blob/master/Docs/images/SequenceDiagram%20-%20login.jpg)

- **Presence Marking:**<br/>
The following diagram shows the interaction and the process between the coach, attendance list, the DB, the Reports and the Management.<br/>
The coach fill the attendance list that update the DB. The DB update the Report class(History table) and then the relevant management members and coaches get notification if needed.

![Sequence diagrams2](https://github.com/benhuri/Mifalot/blob/master/Docs/images/SequenceDiagram2%20-%20attendance%20list.jpg)

### Persistence
The application's data will be saved at Firebase's database, a real-time(NoSQL), cloud-hosted database. The data will be stored as JSON and synchronized in real-time to every connected client. We will build cross-platform app with iOS, Android, and web's SDKs, all of the clients share one real-time Database instance and automatically receive updates.
Data is persisted locally, and even while offline, real-time events continue to fire, giving the end user a responsive experience. When the device regains connection, the real-time Database synchronizes the local data changes with the remote updates that occurred while the client was offline, merging any conflicts automatically.<br/><br/>
#### Data Structure Diagrams:<br/>
![User](https://github.com/benhuri/Mifalot/blob/master/Docs/Diagrams/UserDb_diagram.PNG) <br/> 
![Attendance](https://github.com/benhuri/Mifalot/blob/master/Docs/Diagrams/AttendanceDb_diagram.PNG)

### Non-functional Requirements
 * The server will withstand the load.
 * The web-app should work with all browsers (Especially Chrome, Explorer, Firefox, Opera, Safari and other android browsers).  
 * User verification will be verify by ID and password.
 * The password will be Encrypted by using MD5.
 * The database should be big and quick enough (depends on Mifalot DB).
 * Simple and clear user interface.
 * The application usage will be completely free. 

The design diagrams would help us to see the whole picture of the app's requirements, so we can see where the non-functional requirements should integrate in the app.

## Risk Management:
|  #  | Risk    | Probability <br/> (P) | Severity <br/> (S) | Weight <br/> (P*S)  | Preventive program  | Treatment if occurred              |
| ---- |----- |:----------:|:----------:|:---------:|:---------:|:--------------------------------- |
| 1 | Requirements changes by the client | 3 | 3 | 9 | Modular programming with a lot of components (with the help of class diagram), make prototype straight after the first meeting with client. | Change relevant classes in the modular code, and not the whole program. |
| 2 | Application load | 2 | 3 | 6 | Periodic tests to demonstrate load, and estimate the load expectation with the client. | Server expansion. <br/> 2. By design diagrams, we have better understanding of the system's parts, so we can reduce the application load on relevant pages.|
| 3 | Lack of knowledge of developments software | 2 | 3 | 6 | 1. Picking the right developments crew and make previous preparation <br/> 2. Reading online materials and consultations with experienced people | Take advice from other students who have enough knowledge. |
| 4 | Unfamiliarity with the development environment | 2 | 2 | 4 | Reading online materials and consultations with experienced people | Get advice from the course's crew and see how to figure out a new programming environment. |
| 5 | Unsatisfied client | 1 | 3 | 3 | 1. Make appointments every few weeks <br/> 2. Create prototype at every meeting | Try to understand why the client isn't satisfied and fix the problems we have. |
| 6 | Going off schedule | 1 | 3 | 3 | 1. Correct and reasonable divide of the project to the team members <br/> 2. Well defined goal assignment <br/> 3. Project management board | Release app beta version, with minimal functionality until everything would be completed. |
| 7 | Lower app performance as a result of operation updates | 1 | 2 | 2 | Pushing updates to the application and code improvement | Maintenance of pushing updates to the application and code improvement. |

##### Main risk treatment
The main risk in "Requirements changes by the client". Our client didn't come to the organisation fair, so the requirements wasn't well defined. After the first meeting we discovered that he has other demands than those that was mentioned in the first organisation's document, that was sent to us at the beginning of the course. We will handle this risk with a deeper and tighter surveillance. The prototype we built helped us and the client (Tomer Halperin) understand the parts of the system that we have to deal with, and helped us verify that this is the app he mention to. The diagrams help us understand which classes we will need and which platforms we will use.


#### Security
Passwords encrypted by MD5. We would work with firebase DB, which is already secured.

## Initial Test Plan
This is an initial test plan. This plan will be change through the development process.
 * Accessing from different browsers.
 * Opening dummy accounts and check the behavior.
 * Editing the profile in different sorts of data.
 * Add and remove pupils from the trainer lists.
 * Try to access different teams pupil's data.
 * Check the availability of push notifications by sending massages and attendance form submit.