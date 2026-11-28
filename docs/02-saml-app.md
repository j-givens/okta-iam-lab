# 02: SAML App Integration

## What I did 
After creating the users and groups, I decided to implement app and used a free one provided called RSA SAML Test service Provider. Then, I assigned the app to dept-finance only, and used their website to test the service provider. The test site displays what Okta sends in after a login.

## Settings
**Sign-on method:** SAML 2.0
**Name ID Format:** EmailAddress
**Attributes sent:** email, firstname, lastname
**Assigned to:** dept-finance

The Name ID is how the application knows which user signed in. The user's email address is the form of identification that's used. This means that any email that isn't under the finance group cannot sign in.

## Examples
**Allowed: Kelsey Clark (Finance).** Since the app is assigned to the finance department, and Kelsey Clark is assigned to that group, she is allowed access.
