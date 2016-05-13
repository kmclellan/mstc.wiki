# Application Requirements

Example Use Case - Booking by phone  
Example Use Case - Booking over the internet  
Example Use Case - Payment by phone/in person
Example Use Case - Payment over the internet
Example Use Case - User/Client Registration  
Example Use Case - Oxygen Session Management  
Example Use Case - Evacuation list of building/oxygen chamber occupants (tablet)
Example Use Case - Registration of building occupants (tablet)


Content Management  
 - Static content (this doesn't change much with time) is managed by git
 - Files, pdf's, pictures and other documents: no current opinion on file or database storage except that scanned client documents should only be accesible by approved individuals.
 - Bookings and Client details: database

Styling and Design  
 - Should be changeable by each centre choosing their own template/colour scheme by a system admin.  
 - Interface should be modern and responsive.  

Editing, Updates and Administration  
 - User/Client details: by admins
 - Static content: by a programmer/developer
 - Some information that is stored on users can be update-able directly by those users, some only by admins, some by users themselves but admins will need to be notified of the changes.
 - Deletion of accounts by admins only, request deletion by users
 - As far as possible, changes should be made in a way which allows them to be reversed. 
 - User account deletion should not delete the associated information that allows the centre to track payments and bookings.

Sitemap and Navigation  
 - Restricted Sitemap according to user's system access.
 - Navigation should require as few clicks as possible

Tracking (website statistics)  
 - Creation of new users  
 - How often users log into system
 - How many bookings a user makes - for themselves and for others
 - Log when users make a change (what was changed and from what to what)

Search Engine Optimisation (SEO)  
 - None Required  

Accessibility  
 - Should follow normal accessibility standards as some users will be disabled
 - Help information should be provided unobtrusively with out interfering with a user's ability to tab from one from field to the next.  

Security  
 - Application should be secure as it will contain sensitive information.

Hosting  
 - Hosting needs to be onsite and kept as simple as possible.
 - A simple, small, inexpensive headless linux box dedicated to running the application e.g. Debian or Ubuntu LTS.  

Probably with two SSD hard drives (one for back-up/redundancy)
 - Regular back-ups

Maintenance and Support  
 - Everyday running of the application should not require maintenance and support.
 - Installation and set-up should be straight forward if provided instructions are followed by anyone who has installed a linux distribution before.

Considerations  
Assumptions  
Visitor Interaction  
Other  

