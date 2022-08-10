# Introduction

## Key Relationship

![Portfolio](https://user-images.githubusercontent.com/85743317/170939987-2b34a579-c365-4081-96d3-bfe72ebccdc0.jpeg)

## Important Field Dependencies

Object | Usage Notes | Visibility | Filter & Search Criteria
-- | -- | -- | --
Hyperlink to Portfolio  | Parent |   |  
Hyperlink to Project  | Child |   |  
  |   |   |  

## Available features

### Invite User/s

Using this action button System Admin/s can Invite Portfolio Level Users (Note: Profile Hyperlink) to the Portfolio. And, the invited users will have access to the Portfolio Level Records.

Action Button Reference image from AMIGO App (below image)
![Port_InviteUser](https://user-images.githubusercontent.com/85743317/173758711-04bf9be6-5e15-43ed-8631-3f320fc3cf47.png)

Other than this, using this action button System Admins can also map Organizational Resource Hierarchy for other Level Users Like Portfolio Level (Note: Profile Hyperlink) and Program Level Users (Note: Profile Hyperlink). When Inviting a Portfolio/ Program Level User they will not directly get access to the Organizational Level, but Admin/ Org Level User have to invite them on Portfolio or, Program Level Records in order to give access.

### Other user cases for Invite User Feature

To Invite a Program Level User to Program records please refer to this ref: [Click Here](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Program-(Detail-Page)#invite-users)

### Add Program
In the Portfolio page layout, there is an action button - **'Add Program'**. To add a Program object record associated to the current Portfolio, users need to click on the **'Add Program'** button, which will bring up a modal form containing the fields which are needed to fill for creating a new Program record. After saving it, the Program will be saved and added in the Program tab related list.

![image](https://user-images.githubusercontent.com/85743317/183943514-85660314-0afd-42d4-a82d-866260abcdd4.png)

### Portfolio Evaluation Request

### Program Evaluation Score

### Take Action

## Portfolio Dashboard

### Projected Benefit Across Portfolio
The dashboard component named `Projected Benefit Across Portfolio` in Portfolio object displays the data which is determined from the below calculation:
(Projected Benefit Across Portfolio = Sum of Total Benefit of the related Benefit record/s of the Portfolio)
Benefit is a custom object which has a field named Total Benefit that contains some amount in some specific currencies. A benefit object record is created associated to the organizational hierarchy in which Portfolio is also present. The dashboard component also contains modal functionality, if you click on the dashboard component, a modal will popup which displays-  Name (name of the associated Benefit record), Organization, Portfolio & Program (associated to the Organization) and Total Benefit, in a tabular form. The above mentioned object record/s names are hyperlinks which will navigate us to the record/s page.

![image](https://user-images.githubusercontent.com/85743317/184008494-9cbfe9d3-4e3b-430e-8863-4b0fae6d8ee2.png)

### Realized Benefit Across Portfolio

### Allocated Budget Across Program

### Allocated Budget Across Portfolio

### Used Budget Across Portfolio

### Total Budget Already Used

### Actual Cost Across Organization

### Benefit Analysis

### Cost Analysis

### Business Usage

### **References** - [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Road-Map))
