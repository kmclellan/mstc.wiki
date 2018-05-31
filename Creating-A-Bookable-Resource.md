## Use Case: Creating A Bookable Resource

### Summary

A new bookable resource is added to the system.

### Rationale

Every MS Therapy Centre has a unique blend of resources and services which clients can book.  Centres should be able to add only the resources and services which they provide to the application and not be burdened with an all encompassing array that doesn't really suit them.

Resources are rooms and objects which can be booked by users or are required by bookable services.

### Users

Admin users only

### Preconditions

User must be logged in and an Admin

### Basic Course of Events

1. User goes to resource administration area.
1. Adds a resource. e.g. Room 1
1. Resource is given a chargeable hourly rate.

### Alternative Paths

None

### Postconditions

The list of bookable resources is updated.  The new resource can now be booked just like any other.

### Potential External Resources

 1. https://github.com/tandusrl/acts_as_bookable
 1. https://github.com/kunks001/bookable
 1. https://github.com/hardpixel/active-bookings

### Related User Stories

* [#6](../issues/6) As an admin user I would like to be able to add a bookable resource.
 1. System should suggest previously removed resources.
 1. Resource should be given a chargeable hourly rate.

* [#7](../issues/7) As an admin user I would like to be able to remove a bookable resource.
 1. This does not delete the history of the resource.

* [#8](../issues/8) As an admin user I would like to be able to update the chargeable hourly rates of resources easily.

### Related Use Cases

 1. [[Creating A Bookable Service]]
 1. [[Booking A Resource]]
 1. [[Booking A Service]]
 1. [[Client Self Booking]]
 1. [[Flexible Bookable Service]]