## Use Case: Adding a Donor

### Summary

Adds a donor to the system

### Rationale

Some donors are neither clients nor system users but the system still needs to keep track of, and issue receipts for, their payments/donations.

### Users

Payment User, Admin

### Preconditions

A Payment User or Admin needs to be logged in.

### Basic Course of Events

1. User goes to add donor screen.
1. User selects Donor type: Individual or Business
 1. If Individual donor selected then user enters: Title, First Name, Family Name, address, main phone, secondary phone, and email address for the donor.
 1. If Business Donor is selected then user enters: Full Business name, abbreviated business name (optional), address, Name of a contact in the business, position of the contact, title/sex of contact, phone number of contact, option to add additional contacts

### Alternative Paths

### Postconditions

New donor is added to the system.

### Notes

If a donor has the same post code or phone number of another donor or client then the user should be notified and asked if they are sure that they want to go ahead with adding the donor to the system.