## Use Case: Client Polls and Surveys

### Summary

Client polls are created.  Emails are sent to clients automatically based on various options which provide them a link to their personalised poll.  Admins can view poll results.

### Rationale

Clients should be polled regularily for their feedback on the services that they use and to ensure that none of their details have changed.

### Users

### Preconditions

### Basic Course of Events

1. Admin creates a poll/survey with an introduction, questions and answer choices (including text fields)(all are optional). 
2. Sets sending criteria.  E.g. time since registration, time since last session of x, after nth session of x, date (single or recurring).
3. Admin can view pending polls, recent feedback, amalgamated results of polls...

### Alternative Paths

### Postconditions

### Related User Stories

1. As an admin user I would like to be able to create a survey/poll for users.
 1. Users are sent an email with a link to the poll/survey.

1. As an admin user I would like to be able to review the results of user surveys.

### Notes

See Github for open source survey apps in Ruby e.g.

https://github.com/runtimerevolution/survey