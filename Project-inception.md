# Project Inception / Planning Page

## Process

#### Our main developing method is Agile:
- Customer satisfaction by early and continuous delivery of valuable software.
- Generic code that open to changes at the future.
- Meeting with the customer almost every month.
- Projects are built around motivated individuals, who should be trusted
- All the 4 members are working together on code writing and on documentation. 
- Continuous attention to technical excellence and good design
- Best architectures, requirements, and designs emerge from self-organizing teams
- Regularly, the team reflects on how to become more effective, and adjusts accordingly


#### Steps:
1. Understand the resources that are necessary to the project, and find how we can use them.
1. Design the first app appearance, and the main features it should contain. We should be sure that the app is easy to use.
2. Try to understand the company's database, and see how to connect our app to the database.
3. Write the beginning API for the app.
4. Start writing the first code of the app, and make sure it stays generic.
5. Test application performance and make sure it is easy to use.
6. Make sure that the client is satisfied, so that the application match his expectations.
7. Let small group of testing users try to work with the application, so we can find leaks and problems.   


### Main assignments:

***Requirements*** - Meeting the client (organisation's contact) and decide about the main goals of the application. Write summary document which include the main topic of the meeting. **Estimated Duration: 1 week.**

***Prototype*** - This step includes producing a prototype, afterwards a meeting with the client so we can be sure we satisfied his demands. **Estimated Duration: 2 week**.

***Planning*** - This step includes breaking the whole project into small tasks and planning the schedule, including setting deadlines for each task. **Estimated Duration: 2 weeks.**

***Implementation*** - This step will be divided into 2-3 sprints, while we should achieve great result at the end of each sprint. Every sprint starts by creating tasks and impose them to any staff members, while testing the app after every while. Meet the client at the end of the process, and try to contact him at the end of each sprint. **Estimated Duration: 6 weeks.**

***Testings*** - This step includes application testing, includes other students' testing. **Estimated Duration: 1-2 weeks.**

***Changes*** - If necessary, this step includes making some changes in the application according to the conclusions of the testing step, and also new testings. **Estimated Duration: 1-2 weeks.**

During each step, we make tests.
There might be some unexpected meetings with the client.
The estimated time for finishing the project is by June 2017.


## First features:
The programming language would be typeScript with angular 2.<br/>
We would use Visual studio code for programming and try to adjust our code to make it work with the company's database.<br/>We are going to develop a web app, and not an Android/Apple app at the beginning. 


## Work steps:
1. Meet company's contact and coordinate expectations.
2. Determine costumer's requirements and goals.
3. Determine team's roles and scheduling.
4. Beginning of work and programming. Meet the contact (Tomer Halperin) every month to show progress.
5. Get costumer's feedback and adjust work by it.


## Risk management:
|  #  | Risk    | Probability <br/> (P) | Severity <br/> (S) | Weight <br/> (P*S)  | Preventive response              |
| ---- |----- |:----------:|:----------:|:---------:| -------------------------------- |
| 1 | Application load | 3 | 4 | 12 | Periodic tests to demonstrate load |
| 2 | Going off schedule | 2 | 5 | 10 | 1. Correct and reasonable divide of the project to the team members <br/> 2. Well defined goal assignment  |
| 3 | Unsatisfied client | 2 | 5 | 10 | 1. Make appointments every few weeks <br/> 2. Create prototype at every meeting |
| 4 | Requirements changes by the client | 5 | 4 | 20 | Modular programming with a lot of components | 
| 5 | Lack of knowledge of developments software | 3 | 5 | 15 | 1. Picking the right developments crew and make previous preparation <br/> 2. Reading online materials and consultations with experienced people |
| 6 | Unfamiliarity with the development environment | 3 | 3 | 9 | Reading online materials and consultations with experienced people |
| 7 | Lower app performance as a result of operation updates | 2 | 3 | 6 | Pushing updates to the application and code improvement 


## Basic architecture
![Use case](https://github.com/dudihakakyan/Applications-Use-Cases/blob/master/Mifalot%20-%20UseCase.png)


## Dvelopment tools
Angular2. <br/>
Visual Studio Code IDE.


## Deployment
The project will be deployed and distribute via [firebase](https://firebase.google.com/).


## Code sharing 
Our application code will be shared through this github repository.


## Coding convention
The application will be written with [Angular coding conventions](https://angular.io/styleguide#!#coding-conventions), for reducing the brittleness of the application.


## Version control
Using a master and branches. Each megre will be test and verify for lack of collisions.


## Testing strategy
Regression testing after every code change.<br/>
Let random students check the app to see if it's easy to use after every completed step.<br/>
Check the running complexity while the code programming, and avoid extreme cases. 
