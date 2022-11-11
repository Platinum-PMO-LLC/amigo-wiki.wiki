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
This is the one spot where a user can go to find everything out about themselves and their involvement in this project (it is also the place where their 
bosses and co-workers can go as well to see what is going on with their teammates).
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
When a user opens My Messages, he/she can get at a glance view of the User Timelines that belong to them, and they can recognize some important information along with performing meaningful actions by using the Quick Actions to complete their tasks.
Following are the Fields(Columns) with data and Quick Actions in the My Message function:
* Who Triggered this Message - The person responsible for assigning some specific Role to the User.
* What's My Role - The Role of the User for performing in a particular object record.
* Which Object got Changed - Name of the Object for which the User Timeline is created and role assigned to the current user.
* Changes URL - This displays the name of the record with a hyperlink that will redirect the User to the record page.
* Mark as Read - The User can use this functionality to filter the User timeline list so that it will be easy to differentiate the records in which the user needs to perform any action and not. This action can be performed by selecting True or False from the dropdown beside Mark as Read column heading. (True = Read, False = Unread).
* I'm Done - This field allows the user to mark his/her User Timeline records as Done that is completed all possible actions.
* My Priority - This field allows the User to prioritize his/her work.
* Mass Update - This feature can be used by the User to update the User Timeline records all at once.

## Last Modified Date: 11th Nov. 2022

## References - [People](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/People)