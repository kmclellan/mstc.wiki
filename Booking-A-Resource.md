## Use Case: Booking A Resource

### Summary

The booking of a resource for a user.

### Rationale

MS Therapy Centres can have many resources, some of which can be booked and used by staff and clients and not just services.

### Users

Admin Users

### Preconditions

An admin user must be logged in.

### Basic Course of Events

1. A client contacts an admin user and requests a booking.
2. Admin user goes to booking area.
3. Selects resource to book.
4. Selects time slot.
5. Selects client 
6. Confirms booking.

### Alternative Paths

2. Admin user goes to client's page.
3. Selects resource to book from list of client's most popular bookings
4. Selects time slot(s) (if necessary)
6. Confirms booking

### Postconditions

A resource is booked for a client.

### Related User Stories

[#16](../issues/16)  As an admin user I would like to be able to book a resource for a user.
 1. Should be able to easily book more than one time slot.
 1. Should be able to easily repeat previous bookings.
 1. Should be able to select a recurring schedule.

[#17](../issues/17)  As an admin user I would like to be able to cancel a resource booking.
 1. A reason should be given.
 1. System should suggest previous reasons (perhaps a list that is easy to select from).
