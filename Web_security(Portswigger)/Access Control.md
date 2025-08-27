[Access Control] 
# What is Access Control
Access control is the application of constraints on who or what is authorized to perform actions or access resources. In the context of web applications, access control is dependent on authentication and session management: 

- ***Authentication*** : Confirms that the user is who they say they are 
- ***Session Management*** : Identify which subsequent HTTP requests are being made by that same user 
- ***Access Control*** : Determines whether the user is allowed to carry out actions that they are attempting to perform.

## ***Types of Access Controls***

1. **Vertical Access Control**: Vertical access controls are mechanisms that restricts access to sensitive functionality to specific types of users.
   For example - An administrator can access, modify, delete data from other users accounts but the users with normal privileges cannot do the same for administrator 
2. **Horizontal Access Control** : Horizontal Access Control are mechanisms that restricts access to resources to specific users.
   With horizontal access controls, different users have access to a subset of resources of the same type. For example, a banking application will allow a user to view transactions and make payments from their own accounts, but not the accounts of any other user.
3. **Context-dependent access controls** : Context-dependent access controls restrict access to functionality and resources based upon the state of the application or the user's interaction with it. 
   For example, a retail website might prevent users from modifying the contents of their shopping cart after they have made payment.

# Broken Access Control
[Broken Access Control]

Broken Access Control vulnerability exists when a users can access resources or perform actions that they are not supposed to be able to do.

## Vertical Privilege Escalation
-  If a user can access the functionality that they were not supposed to access then its a vertical privilege escalation. 
	For example: If a non-admin user can access the admin page where they can delete user accounts, then this a case of vertical privilege escalation.

## Unprotected Functionality
- vertical privilege escalation arises where an application does not enforce any protection for sensitive functionality. For example, administrative functions might be linked from an administrator's welcome page but not from a user's welcome page. However, a user might be able to access the administrative functions by browsing to the relevant admin URL.
	For example, a website might host sensitive functionality at the following URL:

`https://insecure-website.com/admin`

This might be accessible by any user, not only administrative users who have a link to the functionality in their user interface. In some cases, the administrative URL might be disclosed in other locations, such as the `robots.txt` file:

`https://insecure-website.com/robots.txt`

Even if the URL isn't disclosed anywhere, an attacker may be able to use a wordlist to brute-force the location of the sensitive functionality.

In some cases, sensitive functionality is concealed by giving it a less predictable URL. This is an example of so-called "security by obscurity". However, hiding sensitive functionality does not provide effective access control because users might discover the obfuscated URL in a number of ways.

Imagine an application that hosts administrative functions at the following URL:

`https://insecure-website.com/administrator-panel-yb556`

This might not be directly guessable by an attacker. However, the application might still leak the URL to users. The URL might be disclosed in JavaScript that constructs the user interface based on the user's role:

```<script> var isAdmin = false; if (isAdmin) { ... var adminPanelTag = document.createElement('a'); adminPanelTag.setAttribute('https://insecure-website.com/administrator-panel-yb556'); adminPanelTag.innerText = 'Admin panel'; ... } </script>``` 

This script adds a link to the user's UI if they are an admin user. However, the script containing the URL is visible to all users regardless of their role.


## Parameter based access control methods 

Some applications determine the user's access rights or role at login, and then store this information in a user-controllable location. This could be:

- A hidden field.
- A cookie.
- A preset query string parameter.

The application makes access control decisions based on the submitted value. For example:

```
https://insecure-website.com/login/home.jsp?admin=true
https://insecure-website.com/login/home.jsp?role=1
```

This approach is insecure because a user can modify the value and access functionality they're not authorized to, such as administrative functions.

## Broken access control resulting from platform misconfiguration

