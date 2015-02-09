## Conceptual Terms

### User
A user is "anyone who uses a computer or network service," such as this app.

**Sources**:
* http://en.wikipedia.org/wiki/User_(computing) - February 9th, 2015

## Domain Terms
Terms specific to travel claim expense management.

### (Expense) Claim
A collection of travel expense data representing a single trip. This includes data such as the reason and destination and travel, as well as a list of Expense Items attached to the claim.

**Sources**:
* http://www.usask.ca/fsd/resources/forms/unifi_travel_claim.pdf
* http://umanitoba.ca/admin/financial_services/media/Guest_and_Student_Travel_Form_2014.pdf

### (Expense) Item
A singular transaction recorded within a parent Claim. These are often simply referred to as Expenses in other sources. To avoid confusion with Claims, we prefer the term Item, which implies that they are usually in a list. The Free Dictionary defines an item as "a single article or unit in a collection, enumeration, or series."

**Sources**:
* http://www.usask.ca/fsd/resources/forms/unifi_travel_claim.pdf
* http://umanitoba.ca/admin/financial_services/media/Guest_and_Student_Travel_Form_2014.pdf
* http://www.thefreedictionary.com/item

- ***Destination***: The location of travel for a Claim or Item.
- ***Claimant***: A User whose goal is to make and manage Claims and Items.
- ***Approver***: A User whose goal is to manage the approval of Claims and to provide Approval Responses.
- ***Response Comment***: The message attached to an Approval Response.
- ***Response Action***: The action that designates the state transition for the Claim being acted on (either Return or Accept).
- ***Approval Response***: The combination of an Approver's action and Comment in response to a submitted Claim.
Return -> (Submitted -> Returned) Approver indicates that claim should not be accepted and allows the Claimant to edit the claim.
Accept -> (Submitted -> Accepted) Approver indicates that the claim should be accepted and *finalizes* the claim. No more edits should be allowed to the claim's data and this response should be the last action taken on the claim.

## Technical terms
Terms specific to system development

- ***Backend Storage***: Model data storage local to phone.
- ***Remote Storage***: Model data storage on ElasticSearch servers.