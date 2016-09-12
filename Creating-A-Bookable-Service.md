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
2. Adds a service. e.g. Physio Circuit
3. Adds resources required by service. (if any)
4. Adds resources which can be used by service. (if any - at least one resource must be selected in either step 3 or 4)
5. Creates timetable.  NB Double booking of resources is not allowed.
 1. First time slot, Select recurrence frequency (daily, weekly, fortnightly, monthly), select day(s) of week/month, select start time, end time.  Select resource(s) (must be available).
 2. Add additional time slots as required.
6. Set review date for timetable.
7. Set end date for timetable. (optional)

### Alternative Paths

None

### Postconditions

The list of bookable services is updated.  The new service can now be booked just like any other.

### Related User Stories

As an admin user I would like to be able to create a bookable service.
 1. System should suggest previously removed services.
 1. Resources may need to be reserved for the service (one or many).
 1. The service may be for a specific type of therapy (see Therapist type).
 1. A specific therapist user may need to be reserved for the service (one or many).

As an admin user I would like to be able to remove a bookable service.
 1. This does not delete the history of the service.
