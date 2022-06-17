# Introduction

## Key Relationship

## Important Field Dependencies

Object | Usage Notes | Visibility | Filter & Search Criteria
-- | -- | -- | --
Hyperlink to Portfolio | Parent |   |  
Hyperlink to Project | Child |   |  
  |   |   |  

## Available features

### Invite User/s

Using this action button System Admin/s can Invite Organization Level Users (Note: Profile Hyperlink) to the Organization. And, the invited users will have access to the Organization Level Records. 

![Org_InviteUser](https://user-images.githubusercontent.com/85743317/173758067-42293943-010c-413f-8797-2c6e4ba02b81.png)

Other than this, using this action button System Admins can also map Organizational Resource Hierarchy for other Level Users Like Portfolio Level (Note: Profile Hyperlink) and Program Level Users (Note: Profile Hyperlink). When Inviting a Portfolio/ Program Level User they will not directly get access to the Organizational Level, but Admin/ Org Level User have to invite them on Portfolio or, Program Level Records in order to give access. 

### Other user cases for Invite User Feature
To Invite a Portfolio Level User to Portfolio records please refer to this reference: [Click Here](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Portfolio-(Detail-Page)#invite-users)

To Invite a Program Level User to Program records please refer to this reference: [Click Here](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Program-(Detail-Page)#invite-users)

### Add Portfolio
In the Organization page layout, there is an action button - 'Add Portfolio'. To add a Portfolio record associated to the current Organization, users need to click on the 'Add Portfolio' button, which will bring up a modal form containing the fields which are needed to fill for creating a new Portfolio record. After saving it, the Portfolio will be saved and added in the Portfolio tab related list.
### Map Resources

## Organization Dashboard

### Organization Portfolios (Tabular Report)

### Portfolio Budget Allocation

The dashboard named `Portfolio Budget Allocation` in Organization object contains the name Portfolio but the value that is populated in it comes is determined from somewhere else. This is a donut chart in which the Estimated Budget field value of the associated Program record/s of the Organization is displayed. The number of chart colours depends on the number of Program records with the Estimated Budget field containing a value, i.e. if there are three program records associated 

![OrgDash(PortBudget)](https://user-images.githubusercontent.com/85743317/174259208-264fc379-d030-412f-8b9a-b7eb6e439c31.png)

### Projected Benefits across Organization

The dashboard named `Projected Benefit Across Organization` in Organization object populates the value which comes from Sum of Total Benefit of the related Benefit record/s of the Organization. If we click on the dashboard a modal appears, that contains the links of Name(name of the associated Benefit record), Organization, Portfolio & Program (associated to the Organization) and Total Benefit o(field of the Benefit record), in a tabular form (Ref: Below Image)

![OrgDash(PrjBen)](https://user-images.githubusercontent.com/85743317/174241855-89bee3cf-0989-4c90-ab88-a5888cfb32a5.png)

### Realized Benefit Across Organization

The dashboard named `Realized Benefit Across Organization` in Organization object populates the value which comes from Sum of Measurement Value(Currency) of the related Benefit record/s of the Organization. If we click on the dashboard a modal appears, that contains the links of Name (name of the associated Benefit record), Organization, Portfolio & Program Financial (associated to the Organization) and Measurement Value(Currency) field of the Benefit record, in a tabular form (Ref: Below Image)

![OrgDashRealizedBen](https://user-images.githubusercontent.com/85743317/174244836-5dbf15fa-11df-42ec-a7b2-22808b4afded.png)

### Allocated Budget Across Portfolio

The dashboard named `Realized Benefit Across Organization` in Organization object populates the value which comes from Sum of Estimated Budget of the related Program record/s of the Organization. If we click on the dashboard a modal appears, that contains the links of Name(name of the associated Program record), Organization, Portfolio (associated to the Organization) and Estimated Budget(field in Program record), in a tabular form (Ref: Below Image)

![OrgDashAllBud](https://user-images.githubusercontent.com/85743317/174245916-84ee9783-dbc6-4d46-80a9-db83a6f69a01.png)

### Used Budget Across Portfolio

The dashboard named `Used Budget Across Organization` in Organization object populates according to the below calculation: 
Used Budget Across Organization = Non Labor Cost + (Time Tracking Hours * User Billing Rate) + Expense Amount of Expense Tracking object

_**Note:**_
Non Labor Cost is a Cost Type pick-list field in the cost object and the value will be picked from the cost record associated to the organization.
Time Tracking Hours - filled 
(Ref: Below Image)

### Total Budget Already Used

### Actual Cost Across Organization

### Benefit Analysis

### Cost Analysis

## Business Usage

## **References** - [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Road-Map))