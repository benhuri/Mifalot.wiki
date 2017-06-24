### About the App

'Mifalot' is a web application that supposed to help the staff members to control the training attendance and supervise the pupils progress and condition. In addition, the application provides the users to send and receive important messages in broadcast distribution, and simplify the communication between all of the staff members of 'Mifalot'.


### Install

Mobile users need to download the application. This is a web application and nothing need to be installed. 

### How to work with the app?

_**Sign-up:**_<br/>
Individual Sign-up is not possible. The organization in charge on the users. The organization can add or remove users.

_**Sign-in:**_<br/>
Every user get his password from the organization. The user name is his ID number.<br/>
Fill user name and password and press on the 'Login' button.<br/>
![Login](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-login.jpeg)

_**Forgot Password:**_<br/>
Every user can restore his password if needed.<br/>
Press on 'Forgot Password' button. In the next screen just fill you email address and press on the 'Send' button.
The password will be send to the user email that noted in the organization database.<br/>
![Forgot Password](https://github.com/benhuri/Mifalot/blob/master/Docs/images/forgotPassword_prototype.PNG)

_**Main Navigator:**_<br/>
After Signing in the user will move to the main navigator. From this page the user can move to 'Attendance check', 'Attendance report', 'Messages', 'Pupils managment' and 'Logout' by press on the relevant button.<br/>
![Main Navigator](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-home.jpeg)

_**Attendance Check:**_<br/>
This feature is available only to users with 'Trainer' permission.<br/>
Every trainer can see only his team's pupils.In case that the trainer has more than one team, he will need to choose the right team. The trainer need to define the current date and mark if the pupil is present or not.In addition, the trainer can write notes about special cases about the presence of the pupils in the text box at the bottom of the page. At the end of the checking the user need to press on save button, the details will be saved automatically in the database and will update the relevant report table. In case that a pupil missing more than twice in a row he area supervisor will get a push notification about this information.<br/>
![Attendance - team](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-presence.jpeg)</br>
![Attendance - pupils](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter1/iter1-attendance%20list.jpeg)

_**Attendance Report:**_<br/>
This feature is available for all the users, but every user can see reports only for pupils than under his responsibilities(for example, trainers will see the pupils they train and area supervisor will see the pupils that train in their area). This page contains a table for each team that detail about every team's pupil attendance history. The table update constantly while the trainer check attendance and it can't be changed.<br/>
![Reports- choose](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter2/iter2-reports.jpg)</br>
![Reports- pupils](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter2/iter2-reportsTable.jpg)

_**Messages:**_<br/>
The purpose of this feature is to send and receive broadcast messages and not personal messages. Every user can send a message if he think it is imported enough that all the other users will know. Every user will get a push notification for every message that one of the other users sent.<br/>
To send a message, the user need to press on 'New Message', pick the title's label that describe his message content and write an appropriate title. The user should write the content of the message and press on 'Send Broadcast'.<br/>
For view a received message, the user need to press on 'Inbox' and pick the wanted message to read.<br/>
Every staff member can create a new message group.<br/>
![Messages- create](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-createChat.jpg)</br>
![Messages- chat](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter3/iter3-chat.jpg)

_**Pupils management:**_<br/>
Every user can choose a team under his management and add or remove pupils according to the group/pupils situation.<br/>
![Pupils management- team](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter2/iter2-pupilsManagement.jpg)</br>
![Pupils management- add](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter2/iter2-addPupills.jpg)</br>
![Pupils management- remove](https://github.com/benhuri/Mifalot/blob/master/Docs/Iteration/Iter2/iter2-removePupils.jpg)

_**Logout:**_<br/>
Pressing on 'Logout' will move the user to the Login page, and the user will be need to login in the next entrance.

### Technical Support and Bugs
For any problem and technical support you can contact us with the contact details at the following page: [Team Page](https://github.com/benhuri/Mifalot/wiki/Team-page).<br/>