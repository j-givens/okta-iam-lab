# OKTA IAM LAB: Deoxys Inc. 

This is a hands-on Identity & Access Management Lab I created within Okta for the fictional company of 15 employees known as Deoxys Inc. In this lab, I worked on SSO through SAML, MFA and access policies, and a password reset runbook for helpdesk. I created this as a risk-free environment to work on my skills, while also getting experience. 

>All users, data, and the company name are all fictional.

## Goal
The goal of this lab is to gain insight on what it's like to handle the tasks that an IAM Analyst does everyday, while also gaining proficiency using a commonly used IdP. In the future, I'd like to use this fictional company for other labs that I have in mind, such as automation or troubleshooting.

## What I used
I used the Okta Integrator Free plan, which I signed up for using my student email. 

## What's in here?
- [Users and groups](docs/01-users-groups.md)
  - 15 fictional users imported via CSV, sorted into 5 department groups
- [SAML App](/docs/02-saml-app.md)
  - Single sign-on app for finance that shows allowed and denied login
- [MFA](/docs/03-MFA.md)
  - Stricter policy for finance that asks for MFA after password (passkey/biometric) 
- [Password Reset Runbook](password-reset.md)
  - Helpdesk book that walks you through a password reset, and asks for identity before anything
- [Planned Additions List](planned.md)
  - A list of things I plan to implement in the future

## Limitations

**Active user limit** 

The plan only allows for 10 active users. After importing 15, only 9 were activated, while the other 6 were staged. Staged users are still assigned groups, but cannot be used to test login. Every login test uses an active account.

**No email automation** 

I cannot do email automation since every email within this lab is fictional. 

## What I'd change
In a real setting, an HR system would be the source of truth for users/departments instead of a CSV. Okta would automatically update any information changed. I'd also add device/network checks for finance, as well as a self-serve password reset.

## What I learned

- **Okta Administration:** Creating users, groups, CSV import, app assignment
- **Single sign-on:** SAML 2.0, testing logins

- **MFA & Access Policy:** Stricter sign-on for accessing sensitive information

- **Group-based access control:** Access is given through department groups
