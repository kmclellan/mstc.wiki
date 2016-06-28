## Use Case: Adding A Form Letter

### Summary

The template for a form letter is added to the system.

### Rationale

When a client registers with the centre a letters need to be sent to their GP to inform them that they will be using the centre's services. The system can be used to generate this letter automatically instead of it being produced manually for each client.  Each centre will want to add it's own letterhead to the system and tweak the letter contents to fit their own needs to minimise the amount of manual work involved in creating each individual letter.

### Users

Admin

### Preconditions

### Basic Course of Events

1. An Admin user creates a form letter using their centre's default letterhead.  
2. They save the letter in xml format and then add the following text to replace/represent the desired information that they want inserted into the letter by the application.

* [Day]
* [Date]
* [Client GP surname]
* [Client GP Address]
* [Client Title]
* [Client Family Name]
* [Client Name] = Name in Full
* [Client Address]
* [Client Date of Birth]
* [His/Her] = Correct possessive adjective for the client
* [MS Therapy Centre] = Centre's name
* [patient’s illness]
* [Physiotherapy Problems]
* [Current Physiotherapy Management]
* [Current Physiotherapy Goals]
* [Therapy Centre’s Phone Number]
* [Therapy Centre’s website]
* [Assigned Physiotherapist]
* [Name of Therapy Centre’s Representative] = Person who is generating letter
* [Position]
* [name of honorary medical advisor]
* [email of honorary medical advisor]
* [telephone number of honorary medical advisor]


### Alternative Paths

### Postconditions