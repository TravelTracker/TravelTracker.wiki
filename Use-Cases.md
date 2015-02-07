### UC.CreateExpenseClaim

###### Actors

Claimant

###### Goal

Claimant creates a new expense claim

###### Trigger

Claimant chooses New Claim option

###### Precondition

Claimant is logged in

###### Postcondition

On success, new expense claim is created.  Claim information is displayed.

###### Basic Flow

1. Claimant selects option to create new expense claim.
2. System displays editable data fields for name (***TODO automatic? uneditable?***), starting date of travel, ending date of travel.
3. Claimant selects an editable data field.
4. System prompts for data input for selected field.
5. Claimant enters data using prompt.
6. System records data as entered.
7. Claimant selects option to save new expense claim.
8. System saves claim and displays information for claim.

###### Exceptions

- 5 Claimaint enters earlier finish date than start date.
    5.1 System displays error.
    5.2 User returns to step 3

- 8 Claimant cancels claim creation.
    8.1 System returns to previous activity.

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

###### Notes

- Date fields default to the current date.



### UC.CreateExpenseClaim

###### Actors

Claimant

###### Goal

Claimant creates a new expense claim

###### Trigger

Claimant chooses New Claim option

###### Precondition

Claimant is logged in

###### Postcondition

On success, new expense claim is created.  Claim information is displayed.

###### Basic Flow

1. Claimant selects option to create new expense claim.
2. System displays editable data fields for name (***TODO automatic? uneditable?***), starting date of travel, ending date of travel.
3. Claimant selects an editable data field.
4. System prompts for data input for selected field.
5. Claimant enters data using prompt.
6. System records data as entered.
7. Claimant selects option to save new expense claim.
8. System saves claim and displays information for claim.

###### Exceptions

- 5 Claimaint enters earlier finish date than start date.
  5.1 System displays error.
  5.2 User returns to step 3
- 8 Claimant cancels claim creation.
  8.1 System returns to previous activity.

###### Qualities

###### Constraints

###### Includes

###### Extends

###### Related Artifacts

###### Notes

- Date fields default to the current date.



