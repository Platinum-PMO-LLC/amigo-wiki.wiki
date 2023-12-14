# Introduction
<p align="justify"> A user is anyone who logs in to Salesforce. They can be employees at your company, such as Sales Reps, Managers, and IT Specialists, who need access to the company's records. Every user in Salesforce has a user account. The user account identifies the user, and the user account settings determine what features and records the user can access.</p> 

## Profiles
<p align="justify">Profiles define how users access objects and data, and what they can do within the application. When you create users, you assign a profile to each one.</p>  
<p><b>In AMIGO there are four user Profiles:</b></p>
<ul> 
<li align="justify"><b>System Administrator (Already exists upon installation)</b> - Administrative users have access to all objects and can view edit modify delete any or all objects. Please note that Administrative Users can overrule the business rules and restrictions/validations set in the code. So, users need to be extra careful while performing operations as an administrator.</li>
<li align="justify"><b>Organization Level User</b> - Organization-level users have visibility and access rights for (one or more) Organization objects and their underlining objects. However, users who belong to one organization, cannot access another organization or the underlying objects of that organization.</li>
<li align="justify"><b>Portfolio Level User</b> - Portfolio level users have visibility and access rights for (one or more) Portfolio objects and their underlining objects. However, the user belongs to one Portfolio, and cannot access another Portfolio or underlying objects of that Portfolio.</li>
<li align="justify"><b>Program Level User</b> - Program level users have visibility and access rights for (one or more) Program objects and their underlining objects. However, users who belong to one Program, cannot access another Program or underlying objects of that Program. </li>
</ul>

## Create Profiles
* From Setup enter Profiles in the Quick Find box and select Profiles.
* From the list of Profiles, find Standard User.
* Click Clone.
* For Profile Name, enter Portfolio Level User (For example).
* Click Save.
* While still on the Portfolio Level User profile page, then click Edit.
* Scroll down to Custom Object Permissions and change the Basic Access for each object to reflect the table below, provided by the list.

## Add users
* From Setup, enter Users in the Quick Find box, then select Users.
* Click New User to add a single user or click Add Multiple Users to add up to 10 users at a time.
* Enter each user's name, email address, and a unique username in the form of an email address. By default, the username is the same as the email address, but you can overwrite this.
* Select the user license you want to associate with the users you create (the license determines which profiles are available for each user).
* Select a Profile.
* Select Generate passwords and notify users via email to email a login name and temporary password to each new user.
* Click Save.

## Records Visibility for different level users
<p align="justify"><b>1. Organization Level User:</b>Organization level users have visibility and access rights for (one or more) Organization objects and their underlining objects. However, users who belong to one organization, cannot access another organization or the underlying objects of that organization.</p>
<p align="justify">To assign a user to organization level access you need to add the user to the Organization using the Organization User Associations functionality. The Steps are given below:</p>
<ul>
<li align="justify">Create a new organization record or open an existing Organization record.</li>
<li align="justify">Click on the Invite User button in the Page layout.</li>
<li align="justify">After clicking on the Invite User button a modal will be opened. Select one or more users from the dropdown lists of Organization level users.</li>
<li align="justify">Click Save. <br>After the record is saved the added user (or Users) gets the permissions of the Organization level user means he/she gets the visibility and access rights for (one or more) Organization objects and its underlining objects.</li>
</ul>
<p align="justify"><b>2. Portfolio Level User:</b>Portfolio level users have visibility and access rights for (one or more) Portfolio objects and their underlining objects. However, the user who belongs to one Portfolio, cannot access another Portfolio or underlying objects of that Portfolio.</p>
<p align="justify">To assign a user to Portfolio level access you need to add the user to the Portfolio record using Portfolio User Associations functionality. The Steps are given below:</p>
<ul>
<li align="justify">Create a new Portfolio record or open an existing Portfolio record.</li>
<li align="justify">Click on the Invite User button in the Page layout.</li>
<li align="justify">After clicking on the Invite User button a modal will be opened. Select one or more users from the dropdown lists of Portfolio level users.</li>
<li align="justify">Click Save. <br>After the record is saved the added user (or Users) gets the permissions of the Portfolio level user, which means he/she gets the visibility and access rights for (one or more) Portfolio object and its underlining objects.</li>
</ul>
<p align="justify"><b>3. Program Level User:</b>Program level users have visibility and access rights for (one or more) Program objects and their underlining objects. However, if the user belongs to one Program, they cannot access another Program or the underlying objects of that Program.</p>
<p align="justify">To assign a user to Portfolio level access you need to add the user to the Portfolio record using Program User Associations functionality. The Steps are given below:</p>
<ul>
<li align="justify">Create a new Program record or open an existing Program record.</li>
<li align="justify">Click on the Invite User button in Page layout.</li>
<li align="justify">After clicking on the Invite User button a modal will be opened. Select one or more users from the dropdown lists of Program level users.</li>
<li align="justify">Click Save. <br>After the record is saved the added user (or Users) gets the permissions of the Program level user, which means he/she gets the visibility and access rights for (one or more) Program object and its underlining objects.</li>
</ul>


## References - [People](https://github.com/Platinum-PMO-LLC/amigo-wiki/wiki/People)

