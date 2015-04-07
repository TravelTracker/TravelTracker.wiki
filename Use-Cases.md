### UC.CreateExpenseClaim

###### Actors

Claimant

###### Goal

Claimant creates a new expense claim

###### Trigger

Claimant chooses New Claim option

###### Precondition

- User is logged in
- Claimant role is selected

###### Postcondition

On success, new expense claim is created.  Claim information is displayed.

###### Basic Flow

1. Claimant selects option to create new expense claim.
2. System displays data fields for claimant name, starting date of travel, ending date of travel.
3. Claimant selects an editable data field.
4. System prompts for data input for selected field.
5. Claimant enters data using prompt.
6. System records data as entered.
7. Claimant selects option to save new expense claim.
8. System saves claim and displays information for claim.

###### Exceptions

5 . Claimant enters earlier finish date than start date.  
5 .1 System displays error.  
5 .2 User returns to step 3

7 . Claimant chooses another editable data field.
7 .1 System returns to step 4.

8 . Claimant cancels claim creation.  
8 .1 System returns to previous activity.

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US01.01.01
- US01.02.01
- US01.06.01
- US03.01.01
- US09.01.01

###### Notes

- Date fields default to the current date.





### UC.EditExpenseClaim

###### Actors

Claimant

###### Goal

Claimant edits an existing expense claim

###### Trigger

Claimant selects an existing claim

###### Precondition

- User is logged in
- Claimant role is selected
- Claim is editable (in progress or returned)

###### Postcondition

On success, new existing claim is changed.  Claim information is displayed.

###### Basic Flow

1. Claimant selects existing claim.
3. Claimant selects an editable data field.
4. System prompts for data input for selected field.
5. Claimant enters data using prompt.
6. System records data as entered.
7. Claimant selects option to save new expense claim.
8. System saves claim and displays information for claim.

###### Exceptions

5 . Claimant enters earlier finish date than start date.  
5 .1 System displays error.  
5 .2 Claimant returns to step 3.

7 . Claimant chooses another editable data field.
7 .1 System returns to step 4.

8 . Claimant cancels claim creation.  
8 .1 System returns to previous activity.

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseClaim

###### Related Artifacts

- US01.04.01
- US07.03.01
- US07.04.01
- US07.05.01
- US09.01.01

###### Notes

- Date fields default to the current date.
- EditExpenseClaim has a superset of displayed information and editable fields compared to CreateExpenseClaim





### UC.DeleteExpenseClaim

###### Actors

Claimant

###### Goal

Claimant deletes a Claim.

###### Trigger

Claimant selects Delete Claim option.

###### Precondition

- User is logged in
- Claimant role is selected

###### Postcondition

Claim is removed from system.

###### Basic Flow

1. System prompts user for delete confirmation.
2. User confirms deletion.
3. System removes Claim.
4. System displays (updated) list of Claims.

###### Exceptions


2 . Claimant cancels confirmation.  
2 .1 System closes confirmation dialogue

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US01.05.01
- US09.01.01

###### Notes




### UC.SubmitExpenseClaim

###### Actors

Claimant

###### Goal

Claimant submits a Claim to the Approvers.

###### Trigger

Claimant activates submission process.

###### Precondition

- User is logged in
- Claimant role is selected
- Completed Claim exists

###### Postcondition

Claim is changed to submitted status.

###### Basic Flow

1. User views an individual Claim.
2. System prompts user for submit confirmation.
3. User confirms submission.
4. System changes Claim status to submitted.
5. System displays (updated) Claim.

###### Exceptions

1 . Claim is not yet completed.
1 .1 System does does not prompt for confirmation.
1 .2 Claimant returns to 1.

2 . Claimant cancels confirmation.  
2 .1 System closes confirmation dialogue.

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US07.01.01
- US07.02.01

###### Notes





### UC.ListExpenseClaimsClaimant

###### Actors

Claimant

###### Goal

Claimant views list of all claims belonging to that Claimant

###### Trigger

User logs in or chooses list claims option.

###### Precondition

- User is logged in
- Claimant role is selected (default)

###### Postcondition

Claim list is displayed.

###### Basic Flow

1. Claimant logs in.
2. System displays list of claim items from most recent to oldest, each displaying starting date of travel, list of destinations, status, tags, total currency amounts.

###### Exceptions

###### Qualities

###### Constraints

Only claims belonging to the Claimant shall be displayed.

###### Includes

###### Extends

###### Related Artifacts

- US02.01.01
- US02.02.01
- US07.04.01

###### Notes




### UC.FilterClaimsByTag

###### Actors

Claimant

###### Goal

Claimant views list of all claims belonging to that Claimant, filtered by Tag name

###### Trigger

User enters text into filter box.

###### Precondition

UC.ListExpenseClaimsClaimant is completed.<br>
Tag(s) Exist.

###### Postcondition

Filtered claim list is displayed.

###### Basic Flow

1. System lists claims.
2. User enters a character into tag filter field.
3. System filters list of claims with tags matching entered string.

###### Exceptions

2.1 User enters space character<br>
2.2 System filter is unaffected<br>
2.3 User enters another character<br>
2.4 System filters by set union of space-delimited terms<br>

###### Qualities

Usability - US04.08.01

Storage Performance - US06.04.01

###### Constraints

Only claims belonging to the Claimant shall be displayed.<br>
Only claims with tags matching some or all of the search strings shall be displayed.<br>

###### Includes

###### Extends

UC.ListExpenseClaimsClaimant

###### Related Artifacts

- US03.03.01

###### Notes





### UC.ListExpenseClaimsApprover

###### Actors

Approver

###### Goal

Approver views list of all claims that have been submitted

###### Trigger

User selects Approver role from Claims List.

###### Precondition

- User is logged in
- Approver role is selected

###### Postcondition

List of submitted Claims is displayed

###### Basic Flow

1. System displays all submitted expense claims showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name
2. The system sorts the claims based on starting date of travel, oldest first

###### Exceptions

1.1 No claims to display, A line of text "No submitted claims at this time" should be in place of the list

###### Qualities

###### Constraints

Only claims with status submitted are displayed

###### Includes

###### Extends

- UC.ListExpenseClaims

###### Related Artifacts

- US08.01.01
- US08.02.01

###### Notes





### UC.ViewExpenseClaim

###### Actors

User

###### Goal

User views the summary of a single claim

###### Trigger

User clicks on a claim from the claims list

###### Precondition

User is logged in

###### Postcondition

Claim summary is displayed

###### Basic Flow

1. User Enters claim summary activity
2. System displays all information pertaining to that claim:
	* Name
	* Start & End Data
	* Claim Status
	* Destinations
	* Tags
	* Totals
	* Approver Comments

###### Exceptions

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US07.04.01

###### Notes





### UC.ViewExpenseClaimApprover

###### Actors

Approver

###### Goal

Approver views the summary of a single claim

###### Trigger

Approver clicks on a claim from the claims list

###### Precondition

- User is logged in
- Approver role selected
- Submitted claim selected

###### Postcondition

Claim summary is displayed with comment and Approve / Return widget

###### Basic Flow

1. Widget displayed at the bottom of screen to add comments and approve the claim
2. Approver can view any field in the claim

###### Exceptions

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseClaim

###### Related Artifacts

- US08.03.01
- US08.04.01

###### Notes





### UC.ViewExpenseClaimClaimant

###### Actors

Claimant

###### Goal

Claimant views the summary of a single claim

###### Trigger

Claimant clicks on a claim from the claims list

###### Precondition

- User logged in
- Claimant role selected
- Claimant's claim is selected

###### Postcondition

Claim summary is displayed with submission widget

###### Basic Flow

1. Widget displayed at the bottom of screen to save or submit claim

###### Exceptions

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseClaim

###### Related Artifacts

- US01.03.01

###### Notes





### UC.CreateExpenseItem

###### Actors

Claimant

###### Goal

Claimaint creates a new expense item for an existing claim

###### Trigger

Claimant selects add item from expense item list activity

###### Precondition

UC.ListExpenseItemsClaimant is completed

###### Postcondition

A new expense item has been created and associated with the respective claim

###### Basic Flow

1. System presents Expense Item editor with hints in the editable fields and the start date of the claim in the date field
2. Claimant enters expense item editor (for new expense item)
3. Claimant enters Date the expense was incurred
4. Claimant enters Amount and Currency of the expense
5. Claimant Selects a category for the expense
6. Claimant enters a description for the expense
7. Claimant selects add expense item to save the item

###### Exceptions

2.1 Claimant enters a date that is not within the Claim bounds<br>
2.2 System prompts user to select a date within the appropriate range<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US04.01.01
- US04.02.01
- US04.03.01
- US04.04.01
- US09.01.01

###### Notes





### UC.EditExpenseItem

###### Actors

Claimant

###### Goal

Claimaint edits an expense item for an existing claim

###### Trigger

Claimant selects add item from expense item list activity

###### Precondition

- Logged in as claimant

###### Postcondition

An existing expense item has been updated

###### Basic Flow

1. Claimant edits any field in the summary view
2. System saves changes as they happen

###### Exceptions

1.1 Claimaint enters a date that is not within the Claim bounds<br>
1.2 System propmpts user to select a date within the appropriate range<br>

###### Qualities

###### Constraints

###### Includes

- UC.ViewExpenseItem

###### Extends

###### Related Artifacts

- US04.06.01
- US09.01.01

###### Notes




### UC.PhotographReceipt

###### Actors

Claimant

###### Goal

Claimant photographs a receipt associated with an expense item.

###### Trigger

Claimant chooses photograph option from expense item view.

###### Precondition

- UC.EditExpenseItem is complete

###### Postcondition

An existing expense item has been updated with a photo.

###### Basic Flow

1. Claimant selects photograph receipt option.
2. System prompts for camera app.
3. Claimant chooses app.
4. Claimant photographs receipt with app.
5. System displays expense item info.

###### Exceptions

2.1 Claimant cancels app choice<br>
2.2 System goes to step 5<br>

4.1 Claimant cancels in camera app<br>
4.2 System goes to step 5<br>

5.1 Camera app does not return photo<br>
5.2 System goes to step 5<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseItem
- UC.EditExpenseItem
- UC.CreateExpenseItem

###### Related Artifacts

- US06.01.01

###### Notes




### UC.ViewPhotographReceipt

###### Actors

User

###### Goal

User views photograph for a receipt associated with an expense item.

###### Trigger

User chooses view photograph option from expense item view.

###### Precondition

- UC.PhotographReceipt is complete
- UC.ViewExpenseItem is under way

###### Postcondition

An expanded version of receipt photo is displayed.

###### Basic Flow

1. Claimant selects view receipt photograph option.
2. System expands view of photograph.
3. Claimant chooses to close expanded view.
4. System displays expense item info.

###### Exceptions

1.1 Photo does not yet exist<br>
1.2 System goes to step 4<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseItem
- UC.EditExpenseItem
- UC.CreateExpenseItem

###### Related Artifacts

- US06.02.01
- US08.05.01

###### Notes




### UC.DeletePhotographReceipt

###### Actors

Claimant

###### Goal

Claimant deletes photograph for a receipt associated with an expense item.

###### Trigger

User chooses delete photograph option from expense item view.

###### Precondition

- UC.PhotographReceipt is complete
- UC.ViewExpenseItem is under way

###### Postcondition

The photo is deleted from the expense item.

###### Basic Flow

1. Claimant selects delete receipt photograph option.
2. System displays confirmation to delete photograph.
3. Claimant confirms photo delete.
4. System displays expense item info.

###### Exceptions

2.1 Claimant cancels confirmation<br>
2.2 System goes to step 4<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseItem
- UC.EditExpenseItem
- UC.CreateExpenseItem

###### Related Artifacts

- US06.03.01

###### Notes




### UC.DeleteExpenseItem

###### Actors

- Claimant

###### Goal

- Claimant deletes an expense

###### Trigger

- Claimant long-presses on a listed expense, then selects the delete button

###### Precondition

- Claimant is logged in.

###### Postcondition

- Expense item is removed from system.

###### Basic Flow

1. System prompts user for delete confirmation
2. Claimant confirms deletion
3. System removes expense item
4. System displays (updated) list of expense items

###### Exceptions

2 . Claimant cancels confirmation.  
2 .1 System closes confirmation dialogue

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US04.07.01
- US09.01.01

###### Notes





### UC.ListExpenseItems

###### Actors

- User

###### Goal

- User views list of all expenses belonging to that claim

###### Trigger

- User selects view items from claim summary

###### Precondition

User is logged in

###### Postcondition

- Expense item list is displayed.

###### Basic Flow

1. System displays list of claim items from most recent to oldest, each displaying date expense occurred, category, description, amount spent, unit of currency, whether there is a picture receipt, whether there is an attached geolocation, and completeness indicator.

###### Exceptions

1.1 No expenses items exist for this claim<br>
1.2 A Hint of how to add an expense item is shown in place of the list<br>

###### Qualities

###### Constraints

Only expenses belonging to the selected claim are shown

###### Includes

###### Extends

###### Related Artifacts

- US05.01.01
- US08.04.01

###### Notes

This is shared identically by Approvers and Claimants.




### UC.ViewExpenseItem

###### Actors

User

###### Goal

- User views the summary of an expense item

###### Trigger

- User selects expense item from item list

###### Precondition

- User is logged in

###### Postcondition

- Summary of expense item is displayed

###### Basic Flow

1.) System populates all fields of the expense item summary with data from the expense item

###### Exceptions

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US04.05.01
- US08.05.01

###### Notes

This is shared identically between Approvers and Claimants





### UC.AddCommentToExpenseClaim

###### Actors

Approver

###### Goal

- Attach a comment to a submitted claim

###### Trigger

- Select an expense claim from Expense Claim List

###### Precondition

- Logged in as approver

###### Postcondition

- Comment is added to expense claim

###### Basic Flow

1. Approver types his comment in the comment field at the bottom of the Claim Summary
2. Approver then selects return or approve according to the action he wants to perform on the claim.

###### Exceptions

###### Qualities

###### Constraints

###### Includes

###### Extends

- UC.ViewExpenseClaimApprover

###### Related Artifacts

- US08.06.01

###### Notes





### UC.ReturnExpenseClaim

###### Actors

Approver

###### Goal

- Mark a claim as returned

###### Trigger

- Select an expense claim from claim list

###### Precondition

- Logged in as approver

###### Postcondition

- Claim has been denoted as returned system wide

###### Basic Flow

1. Approver Adds a comment for why the claim is being returned
2. Approver selects return button at bottom of summary view
3. System marks the claim as returned, and the claimant is able to make edits

###### Exceptions

###### Qualities

###### Constraints

###### Includes

- UC.AddCommentToExpenseClaim

###### Extends

- UC.ViewExpenseClaimApprover

###### Related Artifacts

- US08.07.01
- US08.08.01

###### Notes





### UC.ApproveExpenseClaim

###### Actors

Approver

###### Goal

- Mark a claim as approved

###### Trigger

- Select an expense claim from claim list

###### Precondition

- Logged in as approver

###### Postcondition

- Claim has been denoted as approved system wide

###### Basic Flow

1. Approver (optionally) Adds a comment
2. Approver selects approve button at bottom of summary view
3. System marks the claim as approved, and the claimant is able to make edits

###### Exceptions

###### Qualities

###### Constraints

###### Includes

- UC.AddCommentToExpenseClaim

###### Extends

- UC.ViewExpenseClaimApprover

###### Related Artifacts

- US08.08.01
- US08.09.01

###### Notes




### UC.ApproveExpenseClaim

###### Actors

Approver

###### Goal

- Mark a claim as approved

###### Trigger

- Select an expense claim from claim list

###### Precondition

- Logged in as approver

###### Postcondition

- Claim has been denoted as approved system wide

###### Basic Flow

1. Approver (optionally) Adds a comment
2. Approver selects approve button at bottom of summary view
3. System marks the claim as approved, and the claimant is able to make edits

###### Exceptions

###### Qualities

###### Constraints

###### Includes

- UC.AddCommentToExpenseClaim

###### Extends

- UC.ViewExpenseClaimApprover

###### Related Artifacts

- US08.08.01

###### Notes




### UC.ManageTags

###### Actors

Claimant

###### Goal

View list of Tags.

###### Trigger

Select manage tags option.

###### Precondition

- User is logged in
- Claimant role selected

###### Postcondition

Tags are listed

###### Basic Flow

1. Claimant chooses to manage tags.
2. System displays list of tags.

###### Exceptions

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US03.02.01

###### Notes




### UC.CreateTag

###### Actors

Claimant

###### Goal

Add Tag to list of Tags

###### Trigger

Select add tag option.

###### Precondition

UC.ManageTags is completed

###### Postcondition

Newly created Tag is listed

###### Basic Flow

1. Claimant chooses to add tag.
2. System prompts for name and confirmation of new tag.
3. Claimant enters name of new tag.
4. Claimant chooses to save new tag.
5. System closes confirmation, displays list of Tags

###### Exceptions

2.1 User cancels Tag addition.
2.2 System goes to Step 5.

4.1 User has entered illegal Tag name.
4.2 System warns of illegal name.
4.3 System returns to step 2

###### Qualities

###### Constraints

###### Includes

###### Extends

UC.ManageTags

###### Related Artifacts

- US03.02.01

###### Notes




### UC.EditTag

###### Actors

Claimant

###### Goal

Change name of a Tag..

###### Trigger

Select change tag name option.

###### Precondition

- Tag exists
- UC.ManageTags is completed

###### Postcondition

Newly modified Tag is listed.  Changes apply to all Claims owned by Claimant.

###### Basic Flow

1. Claimant chooses to rename tag.
2. System prompts for name and confirmation of new name.
3. Claimant enters name of new tag.
4. Claimant chooses to save new tag.
5. System closes confirmation, displays list of Tags

###### Exceptions

2.1 User cancels Tag rename.
2.2 System goes to Step 5.

4.1 User has entered illegal Tag name.
4.2 System warns of illegal name.
4.3 System returns to step 2

###### Qualities

###### Constraints

###### Includes

###### Extends

UC.ManageTags

###### Related Artifacts

- US03.02.01

###### Notes



### UC.DeleteTag

###### Actors

Claimant

###### Goal

Remove Tag.

###### Trigger

Select delete tag option.

###### Precondition

- Tag exists
- UC.ManageTags is completed

###### Postcondition

Deleted Tag removed from list.  Changes apply to all Claims owned by Claimant.

###### Basic Flow

1. Claimant chooses to delete tag.
2. System prompts for confirmation of tag deletion.
3. Claimant chooses to delete tag.
4. System closes confirmation, displays list of Tags

###### Exceptions

2.1 User cancels Tag delete.
2.2 System goes to Step 4.

###### Qualities

###### Constraints

###### Includes

###### Extends

UC.ManageTags

###### Related Artifacts

- US03.02.01

###### Notes


### UC.LoginExistingUser

###### Actors

User

###### Goal

- Proceed passed the login screen to some saved application (or data) state

###### Trigger

- User launches app

###### Precondition

- Username (used to log in) exists in system

###### Postcondition

- User has access to all saved data for that username

###### Basic Flow

1. System displays login screen
2. User enters username, selects login button
3. System sets user as <username> and role to claimant
4. System retrieves data from server for that user

###### Exceptions

4.1 Username doesn't exist<br>
4.1.1 Behavior switches to UC.LoginNewUser <br>

4.2 No connection to server<br>
4.2.2 Prompt User, work in offline mode<br>

###### Qualities

###### Constraints

###### Includes

- UC.LoginNewUser

###### Extends

###### Related Artifacts

###### Notes





### UC.LoginNewUser

###### Actors

User

###### Goal

- Proceed passed the login screen

###### Trigger

- User launches app

###### Precondition

###### Postcondition

- User can proceed to use the app

###### Basic Flow

1. System displays login screen
2. User enters username, selects login button
3. System sets user as <username> and role to claimant
4. System transitions to next screen

###### Exceptions

4.2 No connection to server <br>
4.2.2 Prompt User, work in offline mode<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

###### Notes





### UC.SelectGeolocation

###### Actors

User

###### Goal

- Retrieve a geolocation

###### Trigger

- Add location selected in supporting operation

###### Precondition

- Device has GPS connectivity

###### Postcondition

- Destination is returned, or action is cancelled

###### Basic Flow

1. System displays dialog where user can use their current location or select one on a map
2. User makes selection (See included usecases)
3. User selects OK or Cancle
3. Geolocation is returned to calling activity or action is cancelled

###### Exceptions

###### Qualities

###### Constraints

###### Includes

- UC.SelectGeolocationFromMap
- UC.SelectCurrentGeoLocation

###### Extends

###### Related Artifacts

- US10.01.01
- US10.03.01

###### Notes





### UC.SelectGeolocationFromMap

###### Actors

User

###### Goal

- Select a geolocation from a map

###### Trigger

- User chooses to add a geolocation from map in geolocation selection dialog

###### Precondition

- Device has GPS connectivity

###### Postcondition

- Geolocation is returned, or action is cancelled

###### Basic Flow

1. System displays activity with an interactive map and a message specifying how to select a location
2. User taps on location they would like to set for the returned geolocation
3. System returns to previous activity with geolocation selection dialog open
4. System inserts thumbnail of selected location into dialog

###### Exceptions

1.1 Map cannot display current location<br>
1.1.1 System displays message warning of no GPS connectivity<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US10.02.01

###### Notes





### UC.SelectCurrentGeolocation

###### Actors

User

###### Goal

- Get the users current geolocation

###### Trigger

- User chooses to use current geolocation in geolocation selection dialog

###### Precondition

- Device has GPS connectivity

###### Postcondition

- Geolocation is returned, or action is cancelled

###### Basic Flow

1. User selects "Set to Current Location" in geolocation selection dialog
2. System updates static image in geolocation selection dialog to reflect current location

###### Exceptions

1.1 No GPS connectivity<br>
1.1.1 System displays message warning of no GPS connectivity<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US10.02.01

###### Notes





### UC.AttachGeoLocationToDestination

###### Actors

User

###### Goal

- Associate a geolocation with a destination

###### Trigger

- Add location button selected in Destination Editor

###### Precondition

- Destination exists

###### Postcondition

- Destination is paired with a geolocation

###### Basic Flow

1. System displays geolocation selection dialog
2. User makes selection (UC.SelectGeolocation)
3. User selects "Ok" to dismiss selection dialog
4. Selected geolocation is associated with destination

###### Exceptions

3.1 User hits cancel<br>
3.1.1 System closes geolocation selection dialog, no location is added to destination<br>

###### Qualities

###### Constraints

###### Includes

- UC.SelectGeolocation

###### Extends

###### Related Artifacts

- US01.07.01

###### Notes





### UC.AttachGeoLocationToExpenseItem

###### Actors

User

###### Goal

- Associate a geolocation with an Expense Item

###### Trigger

- Add location button selected in Expense Item Editor

###### Precondition

- Expense Exists

###### Postcondition

- Expense Item is paired with a geolocation

###### Basic Flow

1. System displays geolocation selection dialog
2. User makes selection (UC.SelectGeolocation)
3. User selects "Ok" to dismiss selection dialog
4. Selected geolocation is associated with Expense Item

###### Exceptions

3.1 User hits cancel<br>
3.1.1 System closes geolocation selection dialog, no location is added to destination<br>

###### Qualities

###### Constraints

###### Includes

- UC.SelectGeolocation

###### Extends

###### Related Artifacts

- US04.09.01

###### Notes





### UC.SetHomeLocation

###### Actors

User

###### Goal

- Set a home location for a user

###### Trigger

- Set home location button selected in Claims List Options Menu

###### Precondition

###### Postcondition

- Home location is set for current user

###### Basic Flow

1. System displays geolocation selection dialog
2. User makes selection (UC.SelectGeolocation)
3. User selects "Ok" to dismiss selection dialog
4. Selected geolocation is associated with user as "Home Location"

###### Exceptions

3.1 User hits cancel<br>
3.1.1 System closes geolocation selection dialog, no location is added to destination<br>

###### Qualities

###### Constraints

###### Includes

- UC.SelectGeolocation

###### Extends

###### Related Artifacts

- US10.01.01

###### Notes





### UC.ColorCodeClaimsListByDistanceFromHomeLocation

###### Actors

User

###### Goal

- Color code items in the claims list based on their distance from the users set home location

###### Trigger

- User enters Claims List

###### Precondition

- Home location is set

###### Postcondition

- Claims list items are color coded

###### Basic Flow

1. System displays claims list color codes items based on set home location

###### Exceptions

1.1 No home location set<br>
1.1.1 System displays claims color codes as gray with message "No home location set"<br>

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

- US02.03.01

###### Notes