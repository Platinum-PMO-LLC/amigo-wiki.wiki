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
* NOTE: All of the fields above are "display only"
* My Priority- This is the only field where the user can edit. This field allows the user to prioritize his/her work.

Usage:
When a user opens My Messages, he/she can get at a glance view of the User Timelines that belong to them, and they can also perform meaningful actions by using the following Quick Actions:
* 






## References - [People](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/People)
