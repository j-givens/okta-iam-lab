# 01: Users & Groups

## Starting Point
![Dashboard before building](/screenshots/okta-dashboard-before.png)

As you can see, this company started out with no users, groups, or applications. 

## What I'm building
This is the directory for the fictional company Deoxys Inc., with fake users assigned groups by department. All of the names were created using a fake name generator. The emails follow the format "firstname.lastname@deoxys-inc.example". Since this is a fictional company, the emails cannot belong to a real address.

## Import
Okta makes creating users very easy. Rather than manually putting in a user's first and last name and adding them individually, I decided to import all of the users in a CSV file under Directory > People.
I decided to activate all of them, since I planned to put every user under a specific group or role.

## Creating Groups
With my 15 users, I created 5 groups and assigned the users to them.
- dept-engineering
  - Jose Edwards, George Ferro, Cleveland Lyle, Victor Magnus
- dept-finance
  - Kelsey Clark, Bethany Goodin, John Gresham
- dept-support
  - Linda Witt, Nancy Gift, Dorothy Ransom, Anthony Clark
- dept-hr
  - Jack Cornish, Margaret Mooney, Helen Schweitzer
- it-admins
  - Gary Adams
 
After creating the groups and assigning the users to them, this is what it looks like:

![Groups list after creating the department groups](../screenshots/okta-groups-created.png)

## What went wrong?
**Missing login column** 

When I first imported the CSV, it failed because Okta couldn't find a login column, which I didn't add. To fix this, I added their emails along side their first and last name within the CSV.

**User Limit**

I planned on adding 15 active users for the fictional company, however the Integrator Free Plan doesn't allow me to do so, and limits me to 10 active users instead. I decided to lower the number to 10 active users, and keep the others deactivated. After importing the CSV, 6 of the users became staged, and 9 of them became pending users. I'm still able to give roles & groups to staged users, so this isn't a hassle.

## Decisions

**Test Users** 

I'm going to be using Kelsey Clark (Finance) and Jose Edwards (Engineering) as test users to compare what they see with their group permissions. Each of these users will have their own password set and will be used for testing later. Both of these users use MFA to login, by scanning a QR code from their phone using Okta Verify. 

**Staged Users**

I've decided to leave the staged users as they are, as they're still able to exist and belong to groups. 

