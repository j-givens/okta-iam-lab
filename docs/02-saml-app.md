# 02: SAML App Integration

## What I did 
After creating the users and groups, I decided to implement app and used a free one provided called RSA SAML Test service Provider. Then, I assigned the app to dept-finance only, and used their website to test the service provider. The test site displays what Okta sends in after a login.

## Settings
**Sign-on method:** SAML 2.0

**Name ID Format:** EmailAddress

**Attributes sent:** email, firstname, lastname

**Assigned to:** dept-finance

The Name ID is how the application knows which user signed in. The user's email address is the form of identification that's used. This means that any email that isn't under the finance group cannot sign in.

## Example
**Allowed: Kelsey Clark (Finance).** Since the app is assigned to the finance department, and Kelsey Clark is assigned to that group, she is allowed access.

![Allowed login](../screenshots/clark-saml.png)

**Denied Jose Edwards (Engineering).** Due to Edwards being in the dept-engineering group, he is not allowed access, since the app isn't assigned to that group.

![Denied login](../screenshots/edwards-saml.png)

As you can see, this shows that the permissions properly work, ensuring that people within the finance group have access to the app, and others do not.

## What went wrong?
I made a slight mistake by not giving the finance group permission to the app initially. Other than that, this went smoothly.
