## Use Case: Booking A Service

### Summary

The booking of a service for a client.

### Rationale

MS Therapy Centres can provide many services to their clients which need to be managed and booked.

### Users

Admin Users

### Preconditions

An admin user must be logged in.

### Basic Course of Events

1. A client contacts an admin user and requests a booking.
2. Admin user goes to booking area.
3. Selects service to be book.
4. Selects time slot.
5. Selects client.
6. Confirms booking

### Alternative Paths

2. Admin user goes to client's page.
3. Selects service to book from list of client's most popular bookings
4. Selects time slot (if necessary)
6. Confirms booking

### Postconditions

A service is booked for a client.

### Notes

It could be good to be able to add names to a waiting list for a service, if a cancellation is received then the first client in the queue is notified by email and asked to confirm if they can attend or not.  Perhaps an admin user could also be notified by email so that they can call the client?  What would adequate notification be?  Perhaps person in the queue could define this for themselves?

In case of full services: it would be good to know if a user would have booked a service if it had been available. (provide cost of cancellations, allows analysis of clients who cost the centre through overbooking/last minute cancellations).

### Related User Stories

[#18](../issues/18) As an admin user I would like to be able to book a service for a user.
 1. Should be able to easily book more than one time slot.
 1. Should be able to easily repeat previous bookings.
 1. Some client types may be restricted in the number of bookings that they can make.

[#19](../issues/19) As an admin user I would like to be able to remove or cancel a service booking for a user.
 1. A reason should be given.
 1. System should suggest previous reasons (perhaps a list that is easy to select from).