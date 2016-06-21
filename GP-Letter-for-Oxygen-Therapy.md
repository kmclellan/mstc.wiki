## Use Case: Letter to Client GP

### Summary

Generates a personalised letter for a client's GP (MS Word 2010 format).

(Important - see [Notes](#notes) below.)

### Rationale

When a client registers with the centre a letter needs to be sent to their GP to inform them that they will be using the centre's services.  The system can be used to generate this letter automatically instead of it being produced manually for each client (albeit from a template).

### Users

### Preconditions


### Basic Course of Events

When a new client completes the registration process the letter is included in the notification email to admins.

### Alternative Paths

An admin can generate a new GP notification letter when viewing a client's details.

When a client's doctor's details are updated then the GP letter is included in the notification email to admins.

### Postconditions

Example [GP Notification Letter for Oxygen Therapy](https://github.com/kmclellan/mstc/blob/master/doc/GP%20Notification%20Letter%20(Oxygen%20Therapy).doc)

### Notes

I am not sure how to deal with this at the moment.  

The form letter could be more or less hard coded into the application or it's contents could be determined by each therapy centre (based on a default/example template) with most aspects of the letter maintained in the database.  

In particular, we would need to decide how to handle each centre's individual headers, footers and logos.  As this is an open source project these cannot be hard coded for security reasons.