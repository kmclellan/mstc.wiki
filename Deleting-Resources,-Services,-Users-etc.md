## Use Case: Deleting

### Summary

Deleting a resource, service, user, client etc does not change the past - only the future.

### Rationale

The purpose of the database is not just about managing the present and future of a therapy centre but also keeping a record of the past so that it can be reviewed and analysed.  This means that when things are deleted they can only be deleted from future plans and not from records of the past.

If records, say for a client, contain sensitive data then when the client is removed from the system the sensitive data should either be deleted as well or anonymised - depending on the situation.  Best practises for the handling of sensitive data should be kept in mind throughout the development of the MSTC application.

### Users

### Preconditions

### Basic Course of Events

### Alternative Paths

### Postconditions