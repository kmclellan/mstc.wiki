## Use Case: Managing An Oxygen Therapy Session

### Summary

The management of an Oxygen Therapy session and to record safety checklist has been followed.

### Rationale

One of the main treatments offered by MS Therapy Centres is Hyperbaric Oxygen Therapy.  It would reduce administration time if the management of sessions were integrated with the booking and client records as well as provide an improved level of safety.

### Users

Oxygen Session user

### Preconditions

Oxygen Session user must be logged in

### Basic Course of Events

See: [Oxygen Session](https://github.com/kmclellan/mstc/blob/master/doc/Oxygen%20Session.txt) (in the main repository) for details of a checklist that operators must use during pressurisation as well as other details.

1. Initiate Session, confirm clients present or absent, add clients if required, (on a tablet/convertible so can be read out in the chamber) safety checklist, begin pressurisation, ongoing pressure and safety checks.

1. If the bell is rung then note reasons, add notes to a client if necessary. e.g. ear problems, mask problems

1. At Pressure, masks on, begin the timer.  If timer needs to be paused during the session than note reasons.  Application beeps every 15 minutes for Oxygen level checks.  Take note of when flushes are started and finished, plus the reason for the flush.

1. Alarm sounds at end of the session (normally 60 minutes).

1. Depressurisation checks.

1. See notes below.

### Alternative Paths

None.

### Postconditions

The session is recorded.

### Related User Stories

[#5](../issues/5)  As an Oxygen Session user I would like to be able to manage an oxygen therapy session.

### Related Use Cases

[[Oxygen Chamber Pressurisation Rate]]

### Notes

1. Should the safety checklist wizard be hard-coded into the app or should it be stored in the database?  Initial inclination is to hardcode it but this would make updating it difficult for most non-programmers and modifying it could be difficult for other centres with different needs.

1. Client alerts - click/hover for more information (see client Oxygen Therapy Record - Issues).

1. Show client mask size.

1. Need to be able to abort a session, restart a session, restart a session for a reduced time.