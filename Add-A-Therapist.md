## Use Case: Add A Therapist

### Summary

Classify a system user as a specific type of therapist.

### Rationale

Therapists provide services to clients and need to be able to add notes to a client's record.  They are a unique class of user separate from administrators.  Each type of therapist can only edit/add notes for their type of therapy.

### Users

### Preconditions

### Basic Course of Events

1. Admin user goes to administration area.
1. Selects "Add Therapist"
1. Selects user (using a search tool or from a list - which can be refined by various options).
1. Selects therapy type 
1. Provides an hourly chargeable rate and saves.

### Alternative Paths

1. Selects a user (using a search tool or from a list - which can be refined by various options).
1. Selects "Modify User"
1. Selects "Add Therapist Privileges"
1. Selects therapy type.
1. Provides an hourly chargeable rate and saves.

### Postconditions

### Related User Stories

[#14](../issues/14) As an admin user I would like to be able to make a user a therapist (for a specific therapy).
 1. Each type of therapy a user provides has it's own chargeable hourly rate.

[#15](../issues/15)  As an admin user I would like to be able to remove a therapy/type of therapist from a user's details.
 1. This does not delete any history related to the therapy that was provided by a user.
