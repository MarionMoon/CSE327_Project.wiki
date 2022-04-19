# ****SOFTWARE REQUIREMENTS SPECIFICATION****

# ****FOR****

# ****“FYPD-FIT YOURSELF BY PERFECT DIET”****


## Prepared By

| NAME| ID |
| --- | --- |
| Marion Moon |	1911973642 |
| Fahian Oishy | 1911129642 |
| Nahian Maliha | 1911762642 |
| Md.Amrin Ibna Hasnath | 1922057042 |

#  North South University
#  Software Engineering - CSE327
#  5 March, 2022
# History
| NAME| SRS Description |
| --- | --- |
| Marion Moon |	User Needs, Operating Environment, Constraints |
| Fahian Oishy | Assumptions, Functional and Non-functional Requirements |
| Nahian Maliha | Introduction, Purpose, Intended Audience, Intended use |
| Md.Amrin Ibna Hasnath | Product Scope, Risk Definition, User Class & Characteristic, Overall Description  |


# 1.	INTRODUCTION
In this fast-paced world, to cope up in the race is essential. A healthy lifestyle is long esteemed by all yet not maintained as working human robots like us are unable to find time for themselves. It is often forgotten how valuable health is and preserving it before it is too late is a must. There are several applications out in the market such as BMI checker, calorie counter, healthy diet and what not to get suggestions for healthy meals or how much calories ought to be taken. Unfortunately, it always becomes a hassle to install several applications for various purposes and keep up in the track. An application that would not only keep up with one’s medical records as well as guide towards a healthy timetable along with a balanced food habit in accordance with the medical history is a must. So, here’s “FYPD-Fit Yourself by Perfect Diet” with everything complied in one, which will be with you 24x7 as your health guide.

## 1.1	 Purpose
As desired by users all around the world, we have come up with an application that would not only keep a track of their BMI readings as well as suggest a healthy timetable that would be feasible even during their busy days. The key idea of this project is to make a user-friendly application that would be more efficient and easily availed to provide the best services and reach out to the mass helping them achieve a lifestyle they have always aspired. A software-based system is required to attain this. This is an application, that can be accessible from any part of the globe at any time. Through this application we would be providing the perfect routine and meals that would be in accordance with user’s medical history in order to keep him/her fit and healthy enough to control the disease while providing with the best meal plan.




## 1.2	 Intended Audience
Users from different age groups who may/may not have a medical history but aspire to find a solution to their unhealthy and irregular lifestyle with expert’s guidance.
 
## 1.3	 Intended Use
Developers:
Developers can use this SRS to easily understand what’s the project about, which part they should focus more, which part to improve, find if there is any scope to add new features or function for any upgrade.
Project Testers:
Testers can use this SRS to test the software as per requirements. This will make the testing more Organized as from SRS testers can easily get the idea where to look and what error or bug they should be looking for.
Marketing Department:
Marketing department can use this SRS to get an idea about what they are going to promote and what are the features of this project and how these features will help the clients.
General people:
General people can use this SRS to get brief ideas about the services and how they can easily be benefitted with the idea.


## 1.4	 Product Scope
Primarily, The scope of this document includes an overview of the Healthcare application, detailed information about the requirements, including functional requirements, non-functional requirements and additional constraints of the system. It focuses on Human’s body measurement, health conditions and find out solution with a healthy routine.

## 1.5 Risk Definition
-	As There is no medical team is behind this application may be sometimes it will give User improper information slightly.
-	Use This app in primary purpose. User will be encouraged to take suggestion from prescribed physician.
-	Avoid the application in serious health condition.


# 2 User Class and characteristics

- User Who are worried about Their weight can use this application.
- Who needs a healthy routine to maintain.
- Patient who needs to take medicines in regular basis but can’t remember the time.
- Health Conscious User.

## 2.1 Overall Description
1. All users have their own profiles.
2. Only User can access their account with user id and password. So, information’s have security.
3. System Can reads data like: Height, Weight, find out BMI. Then it gives user some idea regarding his/her health.
4. System takes information about user’s diseases.
5. System give reminder the user who needs take medicines on time.
6. Regarding all information system provides a healthy routine.
7. Admin has the authority to add/delete users, grant permission to users, to generate and view reports.

## 2.2 User Needs:
Our users will be people who are mainly health conscious and prefer to take care of           themselves regularly. Users will be in their 20s to 40s. Users will be able to create their account and use the application for a healthy routine. User can calculate their BMI by giving inputs to know if they are healthy, under-weight or over-weight. User can also get reminder for their medicine time. They have to store their medicine name and time and the app will notify them with an alarm. User can track their water intake every day. They have to give input of how many glasses water they have taken. Then app will remind them time to time how many more glasses of water they need to have. Users will also get proper diet chart based on their height, weight, and diseases. This diet chart will help users to have a healthy life.
## 2.3	 Operating Environment:
The hardware, software and technology used should have following specifications:
- Ability to connect to the Wi-Fi or mobile network.
- Ability to exchange data over the network.
- Touch screen for convenience or Keypad (in case touchpad not available).
- Device must have android version 4.4 or newest versions and application will be developed using android studio.
- Processor with speed of 500 MHz.
- Ability to take input from user.
- Device must have 512MB RAM or above.
- Functional on android only.


## 2.4 Constraints:
Important constraints:
- Login id & password of user must be valid.
- For sign up, valid details must be provided by user.
- New accounts with existing account details cannot be created.
- In the device, sufficient memory must be available in order to store the data.
- Without internet, this application will not work. But previous stored data will show without internet connection if the account is not singed out.
- OS required: Android version 4.4+ on mobile/tablet platform
- This application will not function on iOS.
- The application should work on most home desktop and laptop computers which support JavaScript, HTML and android studio.
## 2.5 Assumptions 
1. Each user must have a valid user id and password.
2. Server must be running for the system to function.
3. Users must log in to the system to access any record.
4. Only the Admin can delete records.

# 3. Requirements
## 3.1 Functional Requirements 
- ###  As a user, I want to create a profile and login to the system so that I can use the platform.

  Confirmation:
1.	Users can create a profile by using their name, email address, phone number, age, height, weight, gender and password.
2.	A registered account login to the system by using email address and password.
3.	By using one email address, user can create only one account.

- ###  As a user, I want to get reminder for my medicine 

  Confirmation:
1.	Users can insert her or his medicine timing.
2.	By inserting user’s medicine timing, user can get the notification.
3.	User can get alarm by this system.

- ###  As a user, I want to get a proper diet chart as my daily routine to be healthy

  Confirmation:
1.	Users can drop her or his proper details to get a healthy diet chart.
2.	User can get his diet chart which is belong to his health issues or diseases.
3.	A proper diet chart can lead user a healthy life.

- ###  As an admin, I want to login into the system

  Confirmation:
1.	Admin can login to the system by using admin id and password.
2.	Admin can see the user list, medicine list, food and diet chart list.
3.	Also, admin can see the admin request page.
4.	Admin can verify by seeing admin request page.

- ###  As an admin, I want to update the Food and diet chart list

  Confirmation:
1.	Admin can update the system by using admin id and password.
2.	Admin can update the food and diet chart list.







## 3.2	 Non-Functional Requirements
- ##	Performance Requirements
1.	After dropping the user’s details and other information, the system will respond within one second.
2.	Capacity-The system must support 1000 people at a time
3.	User interface- The user interface screen will respond within 5 seconds.
4.	Conformity– The system must conform to the Microsoft accessibility.
- ##	Safety Requirements
 If a catastrophic failure, such as a disk crash, causes extensive damage to a      large portion of the database, the recovery method restores a previous copy of the database that was backed up to archival storage and reconstructs a more current state by reapplying or redoing committed transaction operations from the backed-up log, up to the time of failure.
- ##	Security Requirements
All administrative and data input operators have unique logins, so the system can tell who is currently logged in. No intruders are allowed except system administrators, and no one can edit records or sensitive data.






- ##	Software Quality Attributes
1.	AVAILABILITY: The system must be operational at all times.
2.	CORRECTNESS: A bug-free software that meets the client's exact needs and expectations.
3.	MAINTAINABILITY: The ability to maintain, modify, and update information in order to correct system faults.
4.	USABILITY: Software can be used again and again without distortion.
5.	ACCESSIBILITY: The administrator and many other users can access the system but the access level is controlled for each user according to their work scope.


***
