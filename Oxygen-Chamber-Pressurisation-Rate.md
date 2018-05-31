## Use Case: Oxygen Chamber Pressurisation Rate

### Summary

Provides oxygen session user with an indication of the speed of pressurisation of the chamber, estimated time to completion,  and the time the chamber will reach pressure.

### Rationale

Some clients experience pressure equilibrium problems with their ears.  It is important that the chamber isn't pressurised too quickly for them but it is also important to try to stick to a schedule so it helps to know how fast the chamber is pressurising.  In general, a quick pressurisation is 3 ft per minute or 0.5 ft every 10 seconds and a slow pressurisation is 2 ft per minute or 0.5 ft every 15 seconds.  Operators should try to stay within this range.  If a system uses a low power compressor then the rate of pressurisation will decrease with time.  Frequent manual adjustments need to be made in order to maintain a constant rate of pressurisation.  This means that an operator can easily pressurise too quickly (for user comfort) at the start of a session and too slowly at the end of a session (lengthening the time of the whole session and causing issues with the schedule).

### Users

Oxygen session user

### Preconditions

### Basic Course of Events

1. Chamber pressurisation timer is started.  Three times can be displayed - countdown, count-up and an estimated finishing time (I don't know which would be most useful).
1. Predicted pressures (in feet of water and in bar) could be displayed for 2ft/min and 3ft/min rates.
1. Current rate of pressurisation indicator.  This could be based on last the two readings and a slow down factor? The slow down factor could be calculated from experience.  Perhaps the past rate changes for this user at around this length of time into pressurisation and similar pressure?
1. The repository's [Oxygen Session](https://github.com/kmclellan/mstc/blob/master/doc/Oxygen%20Session.txt) file contains details of a checklist that operators must use during pressurisation.
1. To update the system with the current pressure, the User could input the pressure manually, using the submit time for the time of the pressure.  Alternatively, possible pressures could be offered to the user (in boxes) and when a pressure is clicked on then the moment of the click is used for the time of that pressure.
1. There should be a way to correct an incorrect input.

### Alternative Paths

### Postconditions

### Related User Stories

### Notes

In the future, it would be nice to link a digital pressure gauge to the system so that real-time information can be given to the system and the operator.