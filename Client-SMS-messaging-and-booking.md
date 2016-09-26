## Use Case: Client SMS messaging and booking

### Summary

### Rationale

Not all clients have access to the internet for making bookings and to receive verification of their bookings by email.  However, most people have a mobile phone so it would be reasonable to send them verification of their bookings by SMS.  The SMS service could also be used by clients to make and cancel bookings.

Internet SMS services tend to be expensive compared to messages sent from phones.  A phone based SMS gateway - such as the open source [SMSSync](http://smssync.ushahidi.com/) (available on [Google Play](https://play.google.com/store/apps/details?id=org.addhen.smssync) - could be a very practical alternative.   SMSSync supports URLEncoded, JSON and XML via appropriate http methods.  The host phone could be any old android phone that is permanently plugged in and given a fixed IP address on the local network (depending on gateway app used).

Example of cost of phone based SMS: £5/m unlimited with Virgin or 2p per text with pay as you go on three.

Example cost of internet service Twilio: $1/m + 4c per sms sent + 0.75c per SMS received

### Users

### Preconditions

### Basic Course of Events

#### Booking Confirmations

1. Clients who have opted in to SMS Confirmations are sent confirmations of new bookings 10 minutes after the booking (delayed because booking errors are normally fixed quite quickly but not delayed too long in case the error was not spotted).

#### Booking Reminder

1. Clients who have opted in to SMS Reminders are sent a reminder by SMS 24 hours before their appointment.

#### SMS Booking

1. Client texts the MSTC SMS number with the following to make a booking:
1. booking
1. Day or Date of booking e.g. Monday (for the first Monday after today) or 220817 (day month year - separator isn't necessary)
1. Service e.g. 16.5, 24 or 33 for Oxygen Therapy, physio for physiotherapy
1. Start Time in 24hr format

If start time is left out then the client is sent a reply with a numbered list of available times on requested day and asked to reply with a number.

Client is sent a message confirming their name, and the date, time and service of their booking. e.g. "Thank you Mr. J Blog for booking Oxygen Therapy at 33 feet on Monday the 29 August 2016 at 13:15.  Please arrive 15 minutes early."

Alternatively, client could just text "booking" and the system would give them options to confirm in order to build up the booking step by step, text by text.

1. Client texts "booking"
1. Receives a message like: "Please reply with the number of the service which you would like to book 1) Oxygen Therapy 2) Physiotherapy"
1. Client replies "1"
1. 1) 16.5 2) 24 3) 33
1. Client replies "3"
1. "1) Monday, 2) Tuesday, 3) Wednesday, 4) Thursday, 5) Friday, 6) Saturday" (unavailable days would be omitted).
1. Client replies "1"
1. 1) 13:15 2) 15:00
1. Client replies "1"
1. "Thank you Mr. J Blog for booking Oxygen Therapy at 33 feet next Monday (29th August 2016) at 13:15.  Please arrive 15 minutes early."

#### SMS List Bookings ?

1. Client sends "list" to receive a list of their bookings.
1. They are sent a list of their bookings (in multiple messages if required) e.g. 
 1. OT 33 Mon 29/08/16 at 13:15, OT 33 Tue 30/08/16 at 09:45, OT 33 Thu 01/09/16 at 09:30, Physio Mon 05/09/16 at 11:15,  OT 33 Mon 05/09/16 at 13:15, 
 1. OT 33 Mon 12/09/16 at 13:15, OT 33 Mon 19/09/16 at 13:15, OT 33 Mon 26/09/16 at 13:15, OT 33 Mon 03/10/16 at 13:15


### Alternative Paths

### Postconditions

### Related User Stories

1. The application should be able to send and receive SMS messages through an android phone connected to the local network.

1. As an admin user I would like to be able to send a user an SMS message.
 1. Should be able to select a time for the message to be sent.

1. As an admin user I would like to be able to read SMS messages sent by the system.

1. As a client user I should be able to make a booking by SMS.
1. As a client user I would like to be able to cancel a booking by SMS.
1. As a client user I would like to be able to receive SMS reminders of my bookings.
1. As a client user I would like to be able to receive summaries of my bookings by SMS.
1. As a client user I would like to be able to tell the centre that I am going to be late for a booking by SMS.
 1. Relevant Therapist user/Oxygen Session User should be notified.
 1. A logged in Admin User should be notified.
