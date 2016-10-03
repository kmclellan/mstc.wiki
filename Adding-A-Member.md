## Use Case: Adding a Member

### Summary

Adds a Member to the system

### Rationale

Some members (of the charity) are neither clients nor system users but the system still needs to keep track of them and facilitate communication with them (e.g. emailing news).

### Users

Payment User, Admin

### Preconditions

A Payment User or Admin needs to be logged in.

### Basic Course of Events

1. Admin or Payment User goes to add member screen.
1. Selects make user a member.
1. Choses user.
1. Completes date of user's membership.
1. Saves

### Alternative Paths

1. Admin or Payment User goes to add member screen.
1. Selects add new member
1. Enters: Title, First Name, Family Name, address, main phone, secondary phone, date of membership, and email address for the member.
 1. System checks to see if member is already a user as the name is typed in.  Shows suggestions.
1. Saves


### Postconditions

New member is added to the system.

### Notes

If a member has the same post code or phone number of another member then the user should be notified and asked if they are sure that they want to go ahead with adding the member to the system.

System sends annual reminders to members to renew their membership.

Membership status is displayed when an admin views a clients details.