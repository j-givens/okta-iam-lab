# Password Reset Runbook

**Purpose**

This is how help desk will reset a forgotten password for an employee within Okta. Identity checks are common, since this is a basic attack.

## Before resetting
- Request must come through the ticket system, or via callback to the number on file
- Ask something an outsider wouldn't know. (ex: employee ID, manager name)
- Escalate if they cannot answer.
- Admin and IT aren't reset by helpdesk. Escalate these accounts.

## Steps
1. In the Admin Console, go to Directory > People and open the user
2. Click [Reset or Remove password]
3. Click [Create a temporary password] and then [Reset Password] at the bottom. Sign user out of all sessions.
4. Give the user the temporary password through an approved channel. Never send the password through email or chat.
5. Make sure the user signs in and chooses a new password. Confirm it works.

![Reset Option](../screenshots/password-reset.png)

## Log within ticket
Who asked? 

What did you check?

What did you do? 

When?

## Escalate
Escalate if
- You cannot verify the person
- Account sends several reset
- They rush you to skip checks
- It's an admin account


## What I'd change

I'm unable to send an email using Okta's free plan, so the temporary password is set by hand from the admin panel. A company would use self-service reset + MFA instead, making this process much easier.


   
