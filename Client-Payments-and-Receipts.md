## Use Case: Client Payments and Receipts

### Summary

The system is used to record payments by clients and to produce printable receipts for them.

### Rationale

An MSTC needs a way to track payments for services.  As the system already tracks and records the services that clients use it can be used to record payments received for thos services.  Receipts can either be printed out by the centre or emailed to the client.

### Users

Payment user

### Preconditions

A payment user is logged into the system

### Basic Course of Events

1. A client asks to pay for their used services.
2. A payment user logs into the system.
3. They go to the client's details
4. Selects Awaiting Payment
5. Presented with a list of services awaiting payment, their individual costs and the grand total due.
6. Deselects the lines/groups that are not going to be paid for (or deselects all, and selects appropriate lines/groups)
7. Is provided a new total for the client after each change.
8. Adds a donation line if client desires.
 1. If client is not registered for gift aid then user is prompted to ask client about gift aid.
 1. When an amount is entered into the donation line then the overall total is automatically updated.
9. Commits selection for payment.
10. Takes payment from client.
11. Issues receipt which is emailed to client as a pdf.
12. Views and prints pdf receipt for client if required.


### Alternative Paths

Client initiated payments over the internet are for a future case use as they require an internet merchant account and a payment processor which can be expensive.

### Postconditions

The receipt is recorded in the system as are the change in payment status for the individual items.
