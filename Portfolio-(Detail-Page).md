# Introduction

<p align="justify">A portfolio is where you're going to house all the different initiatives or programs that your organization has a desire to accomplish. Now, one of the key challenges that just about every organization I've ever been involved with has is that they have many more programs or initiatives that they want to run than they have the resources or the finances to actually accomplish. </p>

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

<p align="justify">Other than this, using this action button System Admins can also map Organizational Resource Hierarchy for other Level Users Like Portfolio Level (Note: Profile Hyperlink) and Program Level Users (Note: Profile Hyperlink). When Inviting a Portfolio/ Program Level User they will not directly get access to the Organizational Level, but Admin/ Org Level User have to invite them on Portfolio or, Program Level Records in order to give access. </p>

### Other user cases for Invite User Feature

To Invite a Program Level User to Program records please refer to this ref: [Click Here](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Program-(Detail-Page)#invite-users)

### Add Program
<p align="justify">In the Portfolio page layout, there is an action button - **'Add Program'**. To add a Program object record associated to the current Portfolio, users need to click on the **'Add Program'** button, which will bring up a modal form containing the fields which are needed to fill for creating a new Program record. After saving it, the Program will be saved and added in the Program tab related list. </p>

![image](https://user-images.githubusercontent.com/85743317/183943514-85660314-0afd-42d4-a82d-866260abcdd4.png)

### Portfolio Evaluation Request

### Program Evaluation Score

### Take Action

## Portfolio Dashboard

### Projected Benefit Across Portfolio

<p align="justify">The dashboard component named `Projected Benefit Across Portfolio` in Portfolio object displays the data which is determined from the `Sum of Total Benefit of the related Benefit record/s of the Portfolio`. Benefit is a custom object which has a field named Total Benefit that contains some amount in some specific currency. A benefit object record is created associated to the organizational hierarchy in which Portfolio is also present. 
</p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184076573-0524dce4-97ea-4711-a594-c2d027b92a72.png)

<p align="justify">The dashboard component also contains modal functionality, if you click on it, a modal will popup which displays - Name (name of the associated Benefit record), Organization, Portfolio & Program (associated to the Organization) and Total Benefit, in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184076421-5a93cce2-4ca9-4c30-ab2e-6736dfc28cc5.png)

### Realized Benefit Across Portfolio

<p align="justify">The dashboard component named `Realized Benefit Across Portfolio` in Portfolio object displays the data which is determined from `Sum of Measurement Value (Currency) of the related Benefit Tracking Details record/s of the Portfolio`. Benefit Tracking Details is a custom object which is a child object of Benefit object, and it contains a field named Measurement Value (Currency) in some specific currencies. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184076241-731d146b-adee-49cd-ae53-e45a61b4331c.png)

<p align="justify">The dashboard component also contains modal functionality, if you click on it, a modal will popup which displays - Name (name of the associated Benefit record), Organization, Portfolio, Program Financial (child object of Program Financial) and Measurement Value (Currency), in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184083180-5ba4edd1-8647-4b3f-bb54-2e8cc7575a2d.png)

### Allocated Budget across Programs

<p align="justify">The dashboard component named `Allocated Budget across Programs` in Portfolio object displays the data which is determined from `Sum of Estimated Budget of the related Program record/s of the Portfolio`. Estimated Budget is a field in the Program object. The value that is populated in the dashboard, is the value of this field present in the Program that is associated to this particular Portfolio. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184298946-2899acc2-5855-4c4f-8011-c9489f11231b.png)

<p align="justify">The dashboard component also contains modal functionality, if you click on it, a modal will popup which displays - Name (name of the associated Program), Organization, Portfolio and Estimated Budget, in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. The modal shows the number of Program record/s that depends on the related Program/s present. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184299227-06a811bc-ec73-4282-a800-3ad9cfa9537c.png)

### Used Budget Across Portfolio

### Total Budget Already Used

### Actual Cost Across Organization

### Benefit Analysis

### Cost Analysis

### Business Usage

### **References** - [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Road-Map))
