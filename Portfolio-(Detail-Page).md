# Introduction

<p align="justify">A portfolio is where you're going to house all the different initiatives or programs that your organization has the desire to accomplish. Now, one of the key challenges that just about every organization I've ever been involved with has is that they have many more programs or initiatives that they want to run than they have the resources or the finances to actually accomplish. </p>

## Key Relationship

![Portfolio](https://user-images.githubusercontent.com/85743317/170939987-2b34a579-c365-4081-96d3-bfe72ebccdc0.jpeg)

## Important Field Dependencies

## Available features

## Highlights Panel

![image](https://user-images.githubusercontent.com/85743317/205826994-8c1607aa-bdb5-4efe-b146-6d2bdbd2ed46.png)

### Approvals

### Add Program
<p align="justify">In the Portfolio page layout, there is an action button - **'Add Program'**. To add a Program object record associated with the current Portfolio, users need to click on the **'Add Program'** button, which will bring up a modal form containing the fields which are needed to fill for creating a new Program record. After saving it, the Program will be saved and added to the Program tab-related list. </p>

![image](https://user-images.githubusercontent.com/85743317/183943514-85660314-0afd-42d4-a82d-866260abcdd4.png)

### Invite User/s

Using this action button System Admin/s can Invite Portfolio Level Users (Note: Profile Hyperlink) to the Portfolio. And the invited users will have access to the Portfolio Level Records.

Action Button Reference image from AMIGO App (below image)
![Port_InviteUser](https://user-images.githubusercontent.com/85743317/173758711-04bf9be6-5e15-43ed-8631-3f320fc3cf47.png)

<p align="justify">Other than this, using this action button System Admins can also map Organizational Resource Hierarchy for other Level Users Like Portfolio Level (Note: Profile Hyperlink) and Program Level Users (Note: Profile Hyperlink). When Inviting a Portfolio/ Program Level User they will not directly get access to the Organizational Level, but Admin/ Org Level User have to invite them on Portfolio or, Program Level Records in order to give access. </p>

### Other user cases for Invite User Feature

To Invite a Program Level User to Program records please refer to this ref: [Click Here](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Program-(Detail-Page)#invite-users)

### Portfolio Evaluation Request

### Program Evaluation Score

## Portfolio Tabs

## Dashboard

### Projected Benefit Across Portfolio

<p align="justify">The dashboard component named `Projected Benefit Across Portfolio` in the Portfolio object displays the data which is determined from the `Sum of Total Benefit of the related Benefit record/s of the Portfolio`. A benefit is a custom object which has a field named Total Benefit that contains some amount in some specific currency. A benefit object record is created associated with the organizational hierarchy in which Portfolio is also present. 
</p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/206222289-b1188986-c25c-46fd-90ae-d7cd7b1a2323.png)

<p align="justify">The dashboard component also contains modal functionality, if you click on it, a modal will popup which displays - Name (name of the associated Benefit record), Organization, Portfolio & Program (associated to the Organization) and Total Benefit, in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184076421-5a93cce2-4ca9-4c30-ab2e-6736dfc28cc5.png)

### Realized Benefit Across Portfolio

The dashboard component named `Realized Benefit Across Portfolio` in the Portfolio object displays the data which is determined from the `Sum of Measurement Value (Currency) of the related Benefit Tracking Details record/s of the Portfolio`. Benefit Tracking Details is a custom object which is a child object of the Benefit object, and it contains a field named Measurement Value (Currency) in some specific currencies. 

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184076241-731d146b-adee-49cd-ae53-e45a61b4331c.png)

<p align="justify">The dashboard component also contains modal functionality, if you click on it, a modal will popup which displays - Name (name of the associated Benefit record), Organization, Portfolio, Program Financial (child object of Program Financial) and Measurement Value (Currency), in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184083180-5ba4edd1-8647-4b3f-bb54-2e8cc7575a2d.png)

### Allocated Budget across Programs

<p align="justify">The dashboard component named `Allocated Budget across Programs` in the Portfolio object displays the data which is determined from `Sum of Estimated Budget of the related Program record/s of the Portfolio`. Estimated Budget is a field in the Program object. The value that is populated in the dashboard, is the value of this field present in the Program that is associated with this particular Portfolio. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184298946-2899acc2-5855-4c4f-8011-c9489f11231b.png)

<p align="justify">The Dashboard component also contains modal functionality, if you click on it, a modal will pop up which displays - Name (name of the associated Program), Organization, Portfolio and Estimated Budget, in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. The modal shows the number of Program record/s that depend on the related Program/s present. </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/184299227-06a811bc-ec73-4282-a800-3ad9cfa9537c.png)

### Used Budget Across Programs

<p align="justify">The Dashboard component named `Used Budget Across Programs` in the Portfolio object displays the data which is determined from:

**Used Budget:** Non-Labor Cost (Cost Type picklist field + (Time Tracking Hours * User Billing Rate) + Expense Amount of Expense Tracking object </p>

**Note:**
<p align="justify">Non-Labour Cost: Cost Type pick-list field in the cost object and the value will be picked from the Cost record associated with this Portfolio. </p>
<p align="justify">Time Tracking Hours: It is filled by the Users under the Work Package/s associated with this Portfolio following its hierarchy. </p>
<p>User Billing Rate: Billing Rate of the Current User</p>
<p align="justify">Expense Amount of Expense Tracking object: The value of the Expense Amount field of the Expense Tracking object associated with this Portfolio </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/205847039-15fb5679-0859-4080-ac01-dbf0f1d2f94e.png)

### Total Budget Already Used

<p align="justify">The Dashboard component named `Total Budget Already Used` in the Portfolio object displays the data which is determined from:

Total Budget already Used Percent: ((Used Budget/Estimated Budget) *100)
Used Budget: Non-Labor Cost (Cost Type picklist field + (Time Tracking Hours * User Billing Rate) + Expense Amount of Expense Tracking object
Estimated Budget: Total Sum of the Estimated Budget Field of the associated Program of the Portfolio

**Note:**
<p align="justify">Non-Labour Cost: Cost Type pick-list field in the cost object and the value will be picked from the Cost record associated with this Portfolio. </p>
<p align="justify">Time Tracking Hours: It is filled by the Users under the Work Package/s associated with this Portfolio following its hierarchy. </p>
<p>User Billing Rate: Billing Rate of the Current User</p>
<p align="justify">Expense Amount of Expense Tracking object: The value of the Expense Amount field of the Expense Tracking object associated with this Portfolio </p>

(Reference Image below)

![image](https://user-images.githubusercontent.com/85743317/205911271-2822f5eb-b7c0-452b-a2e5-769d4f852cba.png)

### Projected Cost Across Portfolio

<p align="justify">The dashboard component named `Projected Cost Across Portfolio` in the Portfolio object displays the data which is determined from the `Sum of Total Cost(Sum of the Quarters fields) of the related Cost Tracking record/s of the Portfolio`.</p>

(Reference Image below)

![206221007-b1618bb7-e431-44f9-88cc-846605f08d4f](https://user-images.githubusercontent.com/85743317/206222590-1af90225-e2c1-4e03-b6a2-5a050654e19a.png)

<p align="justify">The dashboard component also contains modal functionality, if you click on it, a modal will pop up which displays - Name (name of the associated Cost record), Organization, Portfolio, Program and Total Cost, in a tabular form. The above-mentioned object record/s names are hyperlinks which will navigate us to the record/s page. </p>

(Reference Image below)

![205908495-7c2b5272-7e99-481a-9da9-bb5612918b9a](https://user-images.githubusercontent.com/85743317/205911319-5022101a-b95b-4569-97d0-797951893796.png)

### Change Approved

### Changes Request Exposure

### Issues

### Change Request On Portfolio

The dashboard named `Change Request On Portfolio` in the Portfolio object contains a Donut chart that displays the Change Request Log object record/s associated with this particular Portfolio according to their stages of Approval. The chart is divided into different colour shades which depend on the number of Change Request Log object record/s, i.e., if there are three Change Request Log records associated with the Portfolio, then the chart will have three-part with different colours.

(Reference: Below Image)

![206128019-c3a0ccf5-6589-4cd9-a8e8-158e41850921](https://user-images.githubusercontent.com/85743317/206221381-687a57e7-290b-4c9a-b5d4-a851ed8d68a1.png)

This pie chart contains modal functionality. Suppose we click on any of the colour shades a modal appears. In that case, that contains - The Name (name of the associated Change Request Log record), and its higher level hierarchy object record names - Organization, Portfolio & Program in a tabular form. The object record/s names are hyperlinks that navigate to the record/s page.

(Reference: Below Image)

![206128209-6203fd9f-1a07-404e-89c6-5245ed0c3bec (1)](https://user-images.githubusercontent.com/85743317/206215616-a6d9c04b-e2b5-4afb-8c6e-493bb5c8c494.png)

### Program Budget Allocation

### Benefit Analysis

### Cost Analysis

### Portfolio Risk Profile

### Approvals/Decisions Pending

## Details

## Portfolio Level Users

## Portfolio Evaluation Request

## Evaluation Dashboard

## Portfolio Evaluators

## Programs

## Insights & Accelerators

## Other Related

### Business Usage

### **References** - [Organization](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/Organization-(Road-Map))
