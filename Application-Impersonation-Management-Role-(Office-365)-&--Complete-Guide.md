Office 365 provides a role/ right named as application impersonation. This feature allows admin to impersonate another user in an organization to perform any task in his place. When one with a single user account needs to manage multiple user accounts, it becomes essential to have Office 365 application impersonation rights (if you are not an admin).  

Impersonation role allows a user, such as an application engineer, to grant certain rights of the admin to a user account. Using this feature, a user can perform any operations that are granted to impersonated account, instead of the permission granted to their own account. This post is a complete guide for the ones who want to explore about this feature. In the further sections, why there is need to impersonate Office 365 user mailboxes and different methods to set and remove impersonation rights in Office 365 and how to grant application impersonation rights in Office 365 are discussed.


**Need to Impose Office 365 Application Impersonation Rights**

Microsoft Office 365 Impersonation management role is a great feature that allows the admin to represent a user account like an admin and perform any task based on as an authenticated user (but does not provide all the rights of the admin). Below mentioned are the reasons and benefits of impersonating a user’s account:

 1.	Allow a single user account to manage or handle two or more user accounts. 
 2.	A user is allowed to [export multiple mailboxes from Office 365](https://www.systoolsgroup.com/office365-backup/) simultaneously with the help of impersonation role.
 3.	In a large organization, it becomes really difficult for admin to handle everything individually, in this case there is a need to impose the impersonation role to reduce the workload from a single person.
 4.	It is completely an admin managed feature i.e, other than admin no one can remove/ set impersonation rights in Office 365.
 5.	It is originally designed to access one-to-many mailboxes that decrease the complexity and overhead of managing new users that are to be added to the application scope.

**How to Grant Application Impersonation Rights in Office 365**

**There are various benefits of application impersonation management role (Office 365) available. Below mentioned are the methods that a user can use to set application impersonation rights in Office 365: **
* 	By using Powershell
* 	By using Exchange Admin Centre

* 	Grant Application Impersonation Rights in Office 365 using Powershell
To add application impersonation rights in Office 365 using Powershell, a user need to follow the below mentioned steps:

1.  	First, you need to run the Powershell and check its latest version by typing:
                          cmdlet:$PSVersionTable


*                	If the response is empty that means you are using version 1.0.
*               	See the detailed answer for newer versions

2. 	To avoid the issues related compatibility, keep the Powershell updated always
3. 	If you wants to handle the roles or permissions locally then, you need to execute the commands in Exchange Management Shell (EMS)

4. 	To check the impersonation roles are granted or not, execute the command: 
	
	Get-ManagementRoleAssigment-RoleAssignee “<account name>”-Role 	ApplicationImpersonation -Role ApplicationImpersonation- RoleAssigneeType user

	here, <account name> means name of administrator account that you want to check on 	the target server

5.	Now, to add mailbox impersonation role, you need to write the following command:

New-ManagementRoleAssignment -Name:<impersonation Assignment Name> -Role:ApplicationImpersonation -User: “<account name>”

Here, <impersonation Assignment Name> is the name of user’s choice that must be unique

* 	Remove Impersonation Rights in Office 365 Using Powershell
If a user wants to remove the impersonation roles, a user need to write the following command:

Get-ManagementRoleAssignment -RoleAssignee “<account name>” -Role Applicationimpersonation -Role AssigneeType user | Remove- ManagementRoleAssignment

*    	Set Impersonation Rights In Office 365 Using Exchange Admin Centre (EAC)

**To assign application impersonation management role in Office 365, you need to follow the stepwise instruction mentioned below:**

1. 	Using Exchange Admin Center or an admin account, log in to your Microsoft Office 365 account
2. 	Now, on Office 365 access the Exchange tab and go to Permissions in the left pane under Dashboard
3. 	After that click on admin roles and then select Discovery management by double-clicking it in the right pane
4. 	In Discovery Management Window, click on + button to set application impersonation
5. 	Now, from the drop down list select “ApplicationImpersonation” and click on add button then, click on OK button
6. 	To verify, check ApplicationImpersonation has been added under the roles or not
7. 	Now, go to Members section and click on + option, a new Window get appears
8. 	Choose the user name and click on add button --> click OK
9. 	To verify, check the Member section for the user name, if user name is in the list click on Save button, otherwise go to step 7

**Note:** For a small scale business, according to Microsoft Office 365 one can not grant impersonation rights manually. All such permissions are managed by the default admin only.

**Conclusion**
Office 365 application impersonation rights are basically used to represent any user as an admin in his absence. There are various benefits of impersonating rights in office 365 that we have discussed. Now, to solve the problems how to assign application impersonation management role manually, we have discussed two procedures; one is using Powershell and other is by using Exchange Admin Centre. A user can use any of them of the two according to their preference. 

