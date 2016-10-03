## Use Case: Add A Therapy/Type of Therapist

### Summary

A new Therapy/Type of Therapist is added to the system

### Rationale

Every MS Therapy Centre offers different types of therapy which are offered by therapists.  This will allow us to define a user as a therapist for the particular therapy.

Therapists provide services to clients and need to be able to add notes to a client's record.  They are a unique class of user separate from administrators.  Each type of therapist can only edit/add notes for their type of therapy.

### Users

Admin

### Preconditions

### Basic Course of Events

1. Admin user goes to administration area.
1. Selects Add Therapist Type (or Add New Therapy Service)
1. Enters new type into a pop-up box/box on a new page and saves.

### Alternative Paths

### Postconditions

### Related User Stories

[#12](../issues/12) As an admin user I would like to be able to add a therapy/type of therapist to the system.
 1. System should suggest previously removed types of therapy/therapist.

[#13](../issues/13) As an admin user I would like to be able to remove a therapy/type of therapist.
 1. This does not delete any history of the related to the therapy.
 1. There might not be any need for this story as a therapy cannot be offered if no user provides it.