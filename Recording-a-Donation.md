## Use Case: Recording a Donation

### Summary

A donation is Recorded for financial record keeping and receipt generation.

### Rationale

The system records payments for services by clients so if it is also used for recording donations by clients and donors then it can be used to:
1. Keep all receipts in the same place
1. generate more useful reports

### Users

Payment User

### Preconditions

Payment User must be logged in

### Basic Course of Events

1. Payment user goes to Payments and Donations
1. Selects new donation
1. Selects/Enters client or donor who is making the donation
1. Enters amount
1. Selects payment method
1. If payment method is credit/debit card then commits the above for payment
 1. Takes payment from donor
1. Issues receipt which is emailed to donor as a pdf.
1. Views and prints pdf receipt for client if required.

### Alternative Paths

1. A donation can be initiated from a donor's details (donor details would already be completed).
1. A donation can be initiated from a client's details but would be treated as a payment without any line items other than a donation line.

### Postconditions