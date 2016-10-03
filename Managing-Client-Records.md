## Use Case: Managing Client Records

### Summary

Admin users should be able to update client records without destroying important historical data.

Client users should also be able to update their own data without destroying important historical data however, some updates should notify admins with a reason for the update.

### Rationale

Most of the client information stored by the system should not require updating and the rest only rarely.  The main exception would be if the information was in-putted incorrectly in the first place.  There should be little need to change client user information so, to prevent unusual changes, there should be a record of each change with a reason for the change.

### Users

Admin

### Preconditions

Admin user logged in

### Basic Course of Events

1. Admin user goes to client page which contains the client's basic information (see [[User Types and Required User Information]]).  
2. Medical records can be revealed by clicking "Show Medical Records".
3. To edit any of the shown fields the admin user needs to click an edit button.
4. If they want to edit a field that has not been revealed then they still have the option to reveal those fields.
5. The editable fields are displayed appropriately (e.g. text boxes or drop menus) for editing.
6. Changes are made by selecting new options or deleting the text and replacing it.
7. Before an edit(s) can be accepted a reason for the change(s) needs to be given.

### Alternative Paths

Client User Logged In

1. Client user goes to their information page which contains all of their user and client information.
2. They "reveal" the sections that they want to see and edit.
3. They click an edit button
4. The selected information appears in an editable format.
5. They can still reveal fields that were not previously revealed (if they want to).
6. They edit the fields that they want to modify.
7. They click "review changes" to proceed to the next step.
8. They are shown a page asking "Please review the following changes and provide a reason for the changes." The page shows the client's changes (original v new? - or just a list of the new changes?) and provides a text box for their reason.  They then select "Save changes" or "Edit fields" to take them back to the editing page.
9. If they return to the editing page then it is populated with their new data not their old.
10. When they return to the review page it contains their original reason (if one was entered).

### Postconditions

1. Client records now have an optional historical view (previous versions with dates?).
2. If a client record is changed by the client then an admin is notified by email which fields the client changed.  The new and old information remains in the secure system and IS NOT sent in the email.

### Related User Stories

[#25](..issues/25) As an admin I would like to be able to manage a client's record.