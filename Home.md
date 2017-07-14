# Welcome to the WeCare.com-Portal wiki!

***

## OVERVIEW

The application that is created as part of this project is WeCare.com portal. This application consists of 2 actors: 
Elderly
Caregiver
This concept is based on Uber concept. The way drivers and passengers log into a single application using different portals (set of functions for two objects) is incorporated in WeCare.com. The idea originated during Software Engineering academic project created under the guidance of Prof. Leandro Loss. 

Please find the work on the class diagrams and UML design here:
[Link to Google Drive - Shared Docs](https://drive.google.com/file/d/0B001FQ0BkWWqaURhb2xiZS0xWkk/view)

Please find the source code of the project done for Python Programming course, under the guidance of Prof. Srinivasan Mandayam here:
[Link to Github - personal](https://github.com/swetashah10/WeCare.com-Portal)

## PROCESS FLOW

1. Please run this application as a python project in IDLE, as it has been tested to work in IDLE. To run the program, open WeCare.com_project.py in IDLE and “Run Module”. 

Also make sure that the files, CaregiverObjects.p and ElderlyObjects.p are placed in the same location as .py file. The .p files should be placed in any location that is on the path browser of IDLE. Also, please copy and paste the CaregiverObjects_Backup.p and ElderlyObjects_Backup.p files, and rename them to remove the word _Backup from file name. This will ensure that sample data (Elderly and Caregiver objects – 2 each) is loaded into the system when you run program*. 

*If you skip this step, no impact will be there on the program execution. You can register the caregivers and elderly yourself using options 1 and 2. 

****** TEST ******


This is first screen – displays python code documentation. (Gist…)


OVERVIEW:

The application that is created as part of this project is WeCare.com portal. This application consists of 2 actors: 
Elderly
Caregiver
This concept is based on Uber concept. The way drivers and passengers log into a single application using different portals (set of functions for two objects) is incorporated in WeCare.com. The idea originated during Software Engineering academic project created under the guidance of Prof. Leandro Loss. 

Please find the work on the class diagrams and UML design here:
Link to Google Drive – Shared Docs

Please find the source code of the project done for Python Programming course, under the guidance of Prof. Srinivasan Mandayam here:
Link to Github - personal








Process Flow:


Please run this application as a python project in IDLE, as it has been tested to work in IDLE. To run the program, open WeCare.com_project.py in IDLE and “Run Module”. 

Also make sure that the files, CaregiverObjects.p and ElderlyObjects.p are placed in the same location as .py file. The .p files should be placed in any location that is on the path browser of IDLE. Also, please copy and paste the CaregiverObjects_Backup.p and ElderlyObjects_Backup.p files, and rename them to remove the word _Backup from file name. This will ensure that sample data (Elderly and Caregiver objects – 2 each) is loaded into the system when you run program*. 

*If you skip this step, no impact will be there on the program execution. You can register the caregivers and elderly yourself using options 1 and 2. 



The screenshot of the first run is displayed. This explains the overall process flow and Assumptions and technical considerations. 

















This is the first portal : General WeCare.com first page (Initial portal) 


You can choose to do any of the services mentioned above like register an Elderly person or register a Caregiver, quit, view the existing caregivers or elderly people who have already registered in the system (unpickled data) and login to specific portals.











Display the Caregivers preloaded into the program using mechanism called Pickling / Unpickling. 





























Display Elderly as well. 
















Login to Elderly portal. You will need to enter exact Name and pin that was entered while registering. For sample data, use Name as displayed in option 5, and use Pin as 1234.





Once you log in as an Elderly person, you will see all the details that are your profile details. Your status depends on whether you have been Served, Being Served, or Not Served. This is included just for readability purpose. 

Before booking a service, you will need to make a note of Active Caregiver’s unique ID, whose services you want to book. 




As seen in image above, please note Caregiver Tejas’s unique ID is : 855. 













Now book a service using the Caregiver unique ID



Once you book a service, and click option 4 to view your booked services: 


Now deactivate / terminate a caregiver’s service. This will also enable the Rating system. The Rating you provide to Caregiver, will be displayed as average of all ratings received by him, and your review text will also appear in his profile. 

The implementation is done up till the point where Caregiver can view his ratings and reviews, however Elderly viewing, can be enhanced in the program, and would be considered as an feature. 



















Reviews for Caregiver on deactivation / termination. 


















On deactivation, the caregiver now changes status from “Booked” to “Active”.



Log out of the portal. 










View Caregivers (option 4) and log in as Caregiver (Tejas, pin: 1234 – from sample data)  











There are currently 3 services (functions) available for Caregiver. He/she can view his/her booked services (along with elderly details) and they can also view their ratings and reviews. 










Log out. 


ERROR HANDLING:

Lot of error handling has been taken care of, like:
If you enter a wrong zipcode, the program will prompt you to enter a valid 5-digit number as a zipcode. 
If you enter an empty pin, program will prompt you to enter a valid pin, till you enter the correct one. 
SSN is mandatory for Caregivers. Hence entering a valid 9-digit number is a must. 
PIN is mandatory for every user as well as Name. 

END.
