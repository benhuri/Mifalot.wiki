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
|1|Distribution|Using distributing platforms such as Microsoft Azure. This is the platform that we will use during the development, it can be a different one than what the organization will want in the future. |High|
|2|Sign-up|New users can sign up to the service using their e-mail. They will provide e-mail address, their name and a password they choose. In addition, the user will have to agree to terms of service. |High|
|3|Sign-in|User can sign in to their profile using their e-mail and the password they have chosen during the sign up session|High|
|4|Activation e-mail|While signing up to the system, an activation e-mail is being sent to the provided e-mail address, for confirming and activating the account.|High|
|5|Erase profile (admin)|An admin can erase the profile according to the organisation policy, or if there is a proof that the user has broke terms of use.|High|
|6|Upload files|User can upload files such as CV, recommendations etc. We must make sure that there are several types of files that can be uploaded, in addition to a virus check. There's also a size limit for uploading. | High |
|7|Change password|User can change the password if he wants.|Medium|
|8|Watch profile|User can Watch his profile|Medium|
|9|Edit profile (user)|User can edit his profile, add fields|Medium|
|10|Forgot password|User can get his password back if he forgot it.|Medium|
|11|Connection to madeinJLM-Company|Syncoronization with the server side.|Medium|
|12|Activation button|The activation button tells the companies if the user is currently looking for a job| Low |
|13|Erase fields|User can erase fields.| Low |
|14|Erase profile (user)|User can erase himself from the system.|Low|
|15|Delete files|User can delete files that he uploaded.|Low|
|16|Statistics|The system will provide statistics such as how much viewers for a profile, how much user found a job using the system.|Low|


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
 * User verification will be verify by user name and password.
 * The password will be Encrypted by using MD5.
 * The database should be big and quick enough.
 * Simple and clear user interface.
 * Before the first use, the user will be required to accept the use terms of the organization.
 * The application usage will be completely free. 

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