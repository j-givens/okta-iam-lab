# 01: Users & Groups

## Starting Point
![Dashboard before building](/screenshots/okta-dashboard-before.png)

As you can see, this company started out with no users, groups, or applications. 

## What I'm building
This is the directory for the fictional company Deoxy Inc., with fake users assigned groups by department. All of the names were created using a fake name generator. The emails follow the format "firstname.lastname@deoxys-inc.example". Since this is a fictional company, the emails cannot belong to a real address.

## Import
Okta makes creating users very easy. Rather than manually putting in a user's first and last name and adding them individually, I decided to import all of the users in a CSV file under Directory > People.
I decided to activate all of them, since I planned to put every user under a specific group or role.

## What went wrong?
**Missing login column** 

When I first imported the CSV, it failed because Okta couldn't find a login column, which I didn't add. To fix this, I added their emails along side their first and last name within the CSV.

**User Limit**

I planned on adding 15 users for the fictional company, however the Integrator Free Plan doesn't allow me to do so, and limits me to 10 active users instead. I decided to lower the number to 10 active users, and keep the others deactivated.
