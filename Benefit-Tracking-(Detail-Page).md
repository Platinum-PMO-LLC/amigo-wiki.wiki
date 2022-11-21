# Introduction

## Key Relationship
The Benefit has a key lookup relationship with Organization, Portfolio, and Program Financial objects, since without these three objects users will not be able to create a Benefit record in AMIGO. Benefit has also lookup relationships with two other objects - Measures & Metrics, and Job Roles, but these are not mandatory. After a Benefit record gets created, the users will be able to link this Benefit with other objects using some quick actions. To know in detail please refer to the: [Available Features Section](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Benefit-Tracking-%28Detail-Page%29/_edit#available-features)

## Important Field Dependencies
<html>
<body>
<!--StartFragment-->

Object | Usage Notes | Visibility |
-- | -- | -- |
Organization | Any changes made in the associated Organization record will be updated in Benefit | Users invited in the parent level objects record (associated Organization, Portfolio & Program) of this Benefit will be able to see this Benefit record. |
Portfolio | Any changes made in the associated Portfolio record will be updated in Benefit | Users invited in the parent level objects record (associated Organization, Portfolio & Program) of this Benefit will be able to see this Benefit record. |
Program Financial | Any changes made in the associated Program Financial record will be updated in Benefit | Users invited in the parent level objects record (associated Organization, Portfolio & Program) of this Benefit will be able to see this Benefit record. |
Measures and Metrics | Any changes made in the associated Measures & Metrics record will be updated in Benefit | Users invited in the parent level objects record (associated Organization, Portfolio & Program) of this Benefit will be able to see this Benefit record. |
Job Roles | Any changes made in the associated Job Roles record will be updated in Benefit | Users invited in the parent level objects record (associated Organization, Portfolio & Program) of this Benefit will be able to see this Benefit record. | 

<!--EndFragment-->
</body>
</html>

## Available Features
In the available features of Benefit, there are some quick actions implemented using which the users will be able to perform some beneficial actions that will improve their work in AMIGO.

### Add Benefit Tracking Details
Using this action button present in the Benefit record page layout, users can create a Benefit Tracking Details record and link it with the Benefit. When the button is clicked, a modal form comes up asking to fill in some fields for creating a Benefit Tracking Details record. After filling out the form, when the record is saved, it gets linked to the Benefit.

### Add Deliverable
Using this action button present in the Benefit record page layout, users can link a Deliverable record with the Benefit. When a User clicks this button, a form opens up that auto-fillup the parent record fields and allows users to select the Deliverable from the lookup (Note: If any Deliverable is already created using the same hierarchy as the particular Benefit).

### Add Benefit Datum 
The user can link the Strategic Datum record with this Benefit with the help of this action button. When a User clicks this button, a form opens up that auto-fillup the parent record fields and allows users to select the Strategic Datum from the lookup (Note: If any Strategic Datum is already created using the same hierarchy as the particular Benefit).

### Add Business Process
Using this action button present in the Benefit record page layout, users can link a Business Process record with the Benefit. When a User clicks this button, a form opens up that auto-fillup the parent record fields and allows users to select the Business Process from the lookup (Note: If any Business Process record is already created using the same hierarchy as the particular Benefit).

### Clear Quarters - This action button clears all the data of the Quarter fields in Benefit all at a time. The quarter field appears depending on the Financial Benefit Type (Financial Benefit (Hard) and Non-Financial Benefit (Soft)). The Quarter fields appear when the Benefit Type is selected as Financial Benefit (Hard). After that, some values can be assigned to those fields as per requirement. If the user wants to clear those data, then he/she can use Clear Quarter quick action to reduce the effort.


## Business Usage

## References - [Value Management](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Value-Management), [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Road-Map))