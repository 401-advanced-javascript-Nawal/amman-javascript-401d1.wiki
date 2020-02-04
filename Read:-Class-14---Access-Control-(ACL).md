# Access Controls
### Access Controls are the selective restriction of resources

* Access Controls are implemented everywhere in computer systems.
* UNIX files have read, write, and execute permissions assigned to owners, groups, and everyone else. 
* Websites have limited access to pages based on the credentials of a user.
* APIs restrict access to internal and external developers differently.
* In our RESTful APIs, it is important to limit access to clients based on credentials. This means a user (Foo) should not be able to delete a users (Bar) resource, unless Bar said that Foo is allowed to. Limiting what actions a user can preform on a given resource is called Access Control
* A user can be given a token at signup and login, and that user can pass that token back to the server on requests with limited access controls.
*  Once the server parses the token, it can determine if the user is authorized to preform the request.

## Application Flow and Access Control
### Applications of all types have varying degrees of access based on user type and UI requirements.

## CMS 
* Allow **admin **users to create categories, content, manage user accounts, and run reports
* Allow **editor **users to create, edit and delete existing content, but not see or manage user accounts
* Allow **guest **users to access (read) content
* Allow **user **users (logged in users) to access (read) content and apply a thumbs-up/down to content, but not change the actual content


## Back End (API Layer)
* Manage the login cycle with the front-end application
* Maintain the User’s database
* Maintain roles for each user
* Authenticate users (basic and bearer)
* Create, manage, and apply Role Based Access Controls
* Maintain and reference their capabilities, based on their role
* Restrict access to features (like routes) based on capabilities

## Front End (Client Layer)
* Initiate the login process
* Store login tokens as cookies
* Manage login state, capabilities
* Control physical & visual access (hide/show/alter) to components based on RBAC rules
* Alter behaviors based on RBAC rules

# 5 steps to simple role-based access control (RBAC)
**RBAC ** : _is the idea of assigning system access to users based on their role in an organization. It's important to remember that not every employee needs a starring role._

* RBAC is nothing more than the idea of assigning system access to users based on their role within an organization.
* The system needs of a given workforce are analyzed, with users grouped into roles based on common job responsibilities and system access needs.
* Access is then assigned to each person based strictly on their role assignment.
* With tight adherence to access requirements established for each role, access management becomes much easier.

## What is the benefit of role based access control?
* With the proper implementation of RBAC, the assignment of access rights becomes systematic and repeatable. Further, it is much easier to audit user rights, and to correct any issues identified.
* RBAC may sound intimidating, but it can in reality be easy to implement, and will make the ongoing management of access rights much easier and more secure.

### Access control lists (ACL) — An ACL is a means of defining access rights by a given user or user group, to a specific object, such as a document.  As a simple example, an ACL could be used to allow users from one department to make changes to a document, while only allowing users from other departments to read the document.

### Attribute-based access control (ABAC) — ABAC, sometimes known as policy-based access control, can use a variety of attributes, including user department, time of day, location of access, type of access required, etc. to determine whether a user’s access request should be granted.






