## Use Case: Creating A Bookable Service

### Summary

A new bookable service is added to the system.

### Rationale

Every MS Therapy Centre has a unique blend of resources and services which clients can book.  Centres should be able to add only the resources and services which they provide to the application and not be burdened with an all encompassing array that doesn't really suit them.

Services are provided by personnel and tend to require specific rooms and/or objects (bookable resources).  Some services can take place in any available room so still require a resource but not a specific resource.

### Users

Admin users only

### Preconditions

User must be logged in and an Admin

### Basic Course of Events

1. User goes to service administration area.
1. Adds a service. e.g. Physio Circuit
1. Adds therapist(s) required by service. (if any)
1. Adds resource(s) required by service. (if any)
1. Adds resources which can be used by service. (if any - at least one resource must be selected in either step 3 or 4)
1. Adds a chargeable hourly rate for the service. (can be negative - i.e. a subsidised service.)
1. Creates timetable.  NB Double booking of resources is not allowed.
 1. First time slot, Select recurrence frequency (daily, weekly, fortnightly, monthly), select day(s) of week/month, select start time, end time.  Select resource(s) (must be available).
 2. Add additional time slots as required.
1. User is presented with a table of charges for each time slot (time slots are presented in groups of indentical length).  The charge is the sum of the hourly charges for the resources, therapists, and service multiplied by the hours of the time slot.  The cost of the service can be tweaked as required for each time slot group.  Groups can be expanded and sub groups can be selected (by day of week, time of day, or even individually) and a separate supplemental charge or subsidy (a negative charge) can be provided to tweak the cost of the service.
1. Set review date for timetable.
1. Set end date for timetable. (optional)


### Alternative Paths

None

### Postconditions

The list of bookable services is updated.  The new service can now be booked just like any other.

### Related User Stories

[#9](../issues/9) As an admin user I would like to be able to create a bookable service.
 1. System should suggest previously removed services.
 1. Resources may need to be reserved for the service (one or many).
 1. The service may be for a specific type of therapy (see Therapist type).
 1. A specific therapist user may need to be reserved for the service (one or many).
 1. Cost of the each service should be calculated automatically but can be tweaked (in groups or individually) with a supplemental charge or subsidy (a negative charge).
 1. A review date for the service schedule can be set which sends reminders (by email) to admins as the review date approaches. 

[#10](../issues/10) As an admin user I would like to be able to remove a bookable service.
 1. This does not delete the history of the service.
