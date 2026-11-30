# OKTA IAM LAB: Deoxys Inc. 

This is a hands-on Identity & Access Management Lab I created within Okta for the fictional company of 15 employees known as Deoxys Inc. In this lab, I worked on SSO through SAML & OIDC, MFA and access policies, JML lifecycle, log review, and a runbook for helpdesk. I created this as a risk-free environment to work on my skills, while also getting experience. 

>All users, data, and the company name are all fictional.

## Goal
The goal of this lab is to gain insight on what it's like to handle the tasks that an IAM Analyst does everyday, while also gaining proficiency using a commonly used IdP. In the future, I'd like to use this fictional company for other labs that I have in mind, such as automation or troubleshooting.

## What I used
I used the Okta Integrator Free plan, which I signed up for using my student email. 

## What's in here?
- [Users and groups](docs/01-users-groups.md)
- [SAML App](/docs/02-saml-app.md)
- [MFA](/docs/03-MFA.md)
- [Password Reset Runbook](password-reset.md)

```mermaid
flowchart LR
    subgraph Directory["Deoxys Inc. directory (15 fake users)"]
        ENG["dept-engineering"]
        FIN["dept-finance"]
        HR["dept-hr"]
        SUP["dept-support"]
        IT["it-admins"]
    end

    OKTA["Okta org<br/>Integrator Free Plan"]
    APP["SAML Test Service Provider"]
    POL["Strict Finance"]

    ENG --> OKTA
    FIN --> OKTA
    HR --> OKTA
    SUP --> OKTA
    IT --> OKTA

```

    OKTA -- "SAML assertion" --> RSA SAML Test Service Provider
    FIN -. "assigned to app" .-> RSA SAML Test Service Provider
    POL -. "sign-in policy" .-> RSA SAML Test Service Provider
```
