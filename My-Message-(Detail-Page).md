# Introduction

## Key Relationship

## Important Field Dependencies

Object | Usage Notes | Visibility | Filter & Search Criteria
-- | -- | -- | --
Hyperlink to Portfolio | Parent |   |  
Hyperlink to Project | Child |   |  
  |   |   |  

## Business Usage
**Functional Requirements**
This is the one spot where a user can go to find everything out about themselves and their involvement in this project (it is also the place where their bosses and co-workers can go as well to see what is going on with their teammates).
Every change that is made to this software impacts someone in some way, shape, or form. The messaging table in the background is the place where all of these changes are written—regardless of how small the change is.
All information that is available with the associated change from the associated table will be written to the record within the User Timeline table.
- User ID and User Role ID fields:
I need this User Timeline message record written for each user represented in the RACI for this record. So if the Action Item record looks like this:
*  Responsible: User01, User02
* Accountable: User01
* Consulted: User03, User04
* Informed: User05, User06

The system will write seven identical records which would look like this in the master user timeline table:
* User01 Responsible
* User02 Responsible
* Accountable (yes, a person can be responsible and accountable for the same thing)
* Consulted
* Consulted
* Informed
* Informed

By default, the "My timeline" object should only show messages associated with that user (as there will be millions of records here)

However,
* The Project Manager should be able to look at anyone on his Team's User Timelines.
* The Program Manager should be able to look at anyone on his program's timelines.
* This might be a place where we would want to use some of the Salesforce hierarchy functionality.

For those fields that do not match anything in the source message writing table, just write “NA” in the message record in the User Timeline table. 

**Simplified approach:**
Simplification of the design of the user timeline to incorporate fewer data attributes (the thought being that the user can just click on the name of the items and hyperlink right to the record for additional details). With that here is the core information that needs to be displayed:
* My role: The role the user plays for that particular record.
* Organization
* Portfolio
* Program
* Project
* Area: These are our sales force objects
* Item Name: The name of the record for the particular record. I would like the associated URL embedded into the name so all they have to do is click on the item name and it will take them directly to the record.
* Last historical comment: Use our "old functionality" that captures the last historical comment and put that comment here.
* Item Priority: This is pulled from the record. I the record does not have a priority, then put "N/A".
* Current Status: The current status of the record.
* Date & Time Stamp
* NOTE: All of the fields above are "display only".
* My Priority- This is the only field where the user can edit. This field allows the user to prioritize his/her work.

**Usage:**
Whenever any object record is sent to Approval, then the user timeline gets created automatically. By opening My Messages
they can get at a glance view. This function is implemented with lots of features that enable a User to perform some meaningful actions. So, let's get to know them in detail.

> Email Instruction

![EmailTemplate](https://user-images.githubusercontent.com/85743317/201317499-266713a5-b7a7-4539-a6f8-5aed84bd8be9.png)

In the Email Instruction column, there is a blue button with an eye icon, clicking on it a modal opens displaying the complete Email Instruction. This email is also received by the user who is assigned as one of the members for the Approval process of the particular record for which the user timeline gets created.

![Screenshot from 2022-11-11 15-33-03](https://user-images.githubusercontent.com/85743317/201318223-a50b5c76-f06b-4789-9612-f8705e94e3af.png)

The modal contains three buttons with the following functions -

* I'm Done - The user can click this button if he/she realizes that the work is done. If the user clicks this button, then refreshes the page, then the checkbox in the I'm Done column will be checked.

![Screenshot from 2022-11-11 16-41-32](https://user-images.githubusercontent.com/85743317/201329029-e3c357bc-c2be-44a7-b721-0fd6341f460f.png)

Users will be able to visualize their User Timeline records by filtering this field by selecting the options from the dropdown. If True is selected then the records that are marked as I'm Done will be populated. And if False is selected then the records that are not marked as I'm Done will be populated.

![Screenshot from 2022-11-11 18-31-16](https://user-images.githubusercontent.com/85743317/201347283-d81f7854-f864-475c-bb52-897dce820411.png)


* Mark as Read - The user can use this button to mark the email template as read. When he/she will click this button and refresh the page, he/she will see that the checkbox in the Mark as Read column of the particular user timeline is checked.

![Screenshot from 2022-11-11 16-49-59](https://user-images.githubusercontent.com/85743317/201330652-49ee5fa4-7db3-456b-ba8d-b330f128b8ff.png)

Users will be able to visualize their User Timeline records by filtering this field by selecting the options from the dropdown. If True is selected then the records that are Marked as Read will be populated. And if False is selected then the records that are not marked as Read will be populated.

![Screenshot from 2022-11-11 18-31-13](https://user-images.githubusercontent.com/85743317/201347621-cfd208bd-ff91-4505-9182-adb1290cc832.png)


* Close - To close the modal.


> Who Triggered this Message - This field or column displays the user name who created the record and send it to Approval Process, and the user timeline got created.

![Screenshot from 2022-11-11 17-06-31](https://user-images.githubusercontent.com/85743317/201332741-6cd7db1c-399e-4872-9b2b-e595a6b597c3.png)


> What's My Role - This field/column displays the Role of the User for which he/she has been assigned (RACI Chart - Responsible, Accountable, Consulted, and Informed) for approving the record.

![Screenshot from 2022-11-11 17-08-44](https://user-images.githubusercontent.com/85743317/201336605-f68f34cc-ca4b-440a-ad86-3979cca11bad.png)



> Which Object got Changed - This field/column displays the name of the Object for which a record has been created and sent for the Approval Process.

![Screenshot from 2022-11-11 17-46-48](https://user-images.githubusercontent.com/85743317/201338891-0d3ccd05-e284-404a-9b35-b1e5f475059d.png)


> Changes URL - This field/column displays the name of the record which is sent for the Approval Process. This contains a hyperlink, by clicking on it, the user will get redirected to that particular record page.

![Screenshot from 2022-11-11 17-49-05](https://user-images.githubusercontent.com/85743317/201339177-8bf154ee-05c4-43f0-abeb-fecf984bcda2.png)


> My Priority - This field is not populated dynamically, Users can edit it manually to set the value as per their priority level. 

![Screenshot from 2022-11-11 17-53-22](https://user-images.githubusercontent.com/85743317/201339941-4b49bfd1-6481-4850-9111-cff09dffc0e3.png)


> Mass Update - The Mass Update quick action in My Messages is a very important feature, which helps users to update multiple user timeline records all at once. 
The user needs to select the records (he/she wants to update) by checking the checkbox beside Email Template and then clicking on the Mass Update button.

![Screenshot from 2022-11-11 18-03-49](https://user-images.githubusercontent.com/85743317/201343900-cb442529-a495-4ac0-89a2-bc0cf1b474f8.png)

A modal will display showing the fields - User Timeline Name, Mark as Read, I'm Done, and My Priority. To update the records the user needs to check the checkboxes of the two fields - Mark as Read and I'm Done, and click on the Update button. After refreshing the page the user will be able to see the change.

![Screenshot from 2022-11-11 18-11-33](https://user-images.githubusercontent.com/85743317/201345444-969d6520-4001-46f5-9c11-5d3754ddda6a.png)

## Last Modified Date: 15th Nov. 2022

## References - [People](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/People)