# Introduction

## Key Relationship

## Important Field Dependencies

Object | Usage Notes | Visibility | Filter & Search Criteria
-- | -- | -- | --
Hyperlink to Portfolio | Parent |   |  
Hyperlink to Project | Child |   |  
  |   |   |  

## Business Usage
**Functional Requirements: **
This is the one spot where a user can go to find everything out about themselves and their involvement in this project (it is also the place where their 
bosses and co-workers can go as well to see what is going on with their teammates).
Every change that is made to this software impacts someone is some way, shape or form. The messaging table in the background is the place where 
all of these changes are written—regardless of how small the change is.
All information that is available with the associated change from the associated table will be written to the record within the User Timeline table.
- User ID and User Role ID fields:
I need this User Timeline message record written for each user represented in the RACI for this record. So if in the Action Item record looks like this:
*  Responsible: User01, User02
* Accountable: User01
* Consulted: User03, User04
*  Informed: User05, User06

The system will write seven identical records which would look like this into the master user timeline table:
* User01 Responsible
* User02 Responsible

* 
* 
* 
* 





## References - [People](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/People)
