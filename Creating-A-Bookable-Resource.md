## Use Case: Creating A Bookable Resource

### Summary

A new bookable resource is added to the system.

### Rationale

Every MS Therapy Centre has a unique blend of resources and services which clients can book.  Centres should be able to add only the resources and services which they provide to the application and not be burdened with an all encompassing array that doesn't really suit them.

Resources are a limited number of rooms and objects required by bookable services.

### Users

Admin users only

### Preconditions

User must be logged in and an Admin

### Basic Course of Events

1. User goes to resource administration area.
2. Adds a resource. e.g. Room 1

### Alternative Paths

None

### Postconditions

The list of bookable resources is updated.  The new resource can now be booked just like any other.

### Related User Stories

As an admin user I would like to be able to add a bookable resource.
 1. System should suggest previously removed resources.

As an admin user I would like to be able to remove a bookable resource.
 1. This does not delete the history of the resource.