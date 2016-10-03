## Use Case: Client Self Booking

### Summary

Client user logs into application over the internet, or locally (with their own device or one the centre provides), to manage their own bookings.

### Rationale

Most people now have access to the internet at home and on their phones.  Centre man hours can be reduced by clients making and managing their own bookings.  Many people would prefer to be able to manage their own bookings themselves rather than having to go through a member of staff.

### Users

Client

### Preconditions

Therapy centre should have a static IP address that can be given a DNS record (CNAME or A record) so that clients can connect to the web server in the centre (only port 80 needs to be forwarded to the server from the router/firewall).

### Basic Course of Events

1. Client log into the application
1. Client is taken to a customer account page which displays their current bookings.  Bookings can be listed or shown in a grid (default chosen by client?).  Grid would be a calendar week that can be scrolled forwards and backwards.  Days in the past would be fainter.
1. Client selects "Make New Booking" and they are asked which type of therapy they would like to make a booking for (their most popular type should appear at the top) which they select.
1. Client is then given a calendar view (scrollable week) with available sessions (unavailable session would be greyed out, selecting one would give a reason why it is unavailable).  Client picks an available session.
1. They are asked to confirm that they want to book "x therapy on the DATE at TIME", they confirm and the booking is saved.

### Alternative Paths

### Postconditions

### Related User Stories

[#20](../issues/20)  As an client user I would like to be able to book a service for myself locally or over the internet.
 1. Should be able to easily book more than one time slot.
 1. Should be able to easily repeat previous bookings.
 1. Some client types may be restricted in the number of bookings that they can make.

[#21](../issues/21)  As an client user I would like to be able to remove or cancel a service booking for myself.
 1. A reason should be given.
 1. System should suggest previous reasons (perhaps a list that is easy to select from).
 3. Clients may be expected to pay for their appointment if they cancel at short notice and for certain reasons.
 4. Last minute cancellations that are moved to available time slots later the same day, for the same service, should be forgiven.