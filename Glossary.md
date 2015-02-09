# Domain Terms
Terms specific to travel claim expense management.

### (Expense) Claim
A collection of travel expense data representing a single trip. This includes data such as the reason and destination and travel, as well as a list of Expense Items attached to the claim.

**Sources**:
* http://www.usask.ca/fsd/resources/forms/unifi_travel_claim.pdf - February 9th, 2015
* http://umanitoba.ca/admin/financial_services/media/Guest_and_Student_Travel_Form_2014.pdf - February 9th, 2015

### (Expense) Item
A singular transaction recorded within a parent Claim. These are sometimes referred to as Expenses or Transactions in other sources and apps. To avoid confusion with Expense Claims, we prefer the term Expense Item or just Item, which implies that they are usually in a list. The Free Dictionary defines an item as "a single article or unit in a collection, enumeration, or series."

**Sources**:
* http://www.usask.ca/fsd/resources/forms/unifi_travel_claim.pdf - February 9th, 2015
* http://umanitoba.ca/admin/financial_services/media/Guest_and_Student_Travel_Form_2014.pdf - February 9th, 2015
* http://www.thefreedictionary.com/item - February 9th, 2015
* http://www.computerworld.com/article/2492648/mobile-apps/10-smartphone-apps-that-can-help-track-your-expenses.html - February 9th, 2015

### User
A user is "anyone who uses a computer or network service," such as this app.

**Sources**:
* http://en.wikipedia.org/wiki/User_(computing) - February 9th, 2015

### Claimant
A User who creates and edits Claims.

**Sources**:
* http://dictionary.reference.com/browse/claimant - February 9th, 2015

### Approver
A User approves Claims. In this specific app, Approvers create Approval Responses (see the App-Specific Terms section).

**Sources**:
* http://dictionary.reference.com/browse/approver - February 9th, 2015

---

# App-Specific Terms
Terms which have a specific meaning within the context of TravelTracker. These terms are mostly used internally to distinguish specific concepts.

### Approval Response
The combination of an Approver's action and Comment in response to a submitted Claim. The word "approval" is used to indicate that it relates to the Claim's approval Status, and the world "response" is used to indicate that it is a reply on behalf of an Approver.

**Sources**:
* http://dictionary.reference.com/browse/approval - February 9th, 2015
* http://dictionary.reference.com/browse/response - February 9th, 2015

### Response Comment
The message attached to an Approval Response which may include accounting details

### Response Action
The action that designates the state transition for the Claim being acted on. The two possible actions are:
* **Return**: Approver indicates that claim should not be accepted and allows the Claimant to edit the claim. The Claim Status changes to Returned.
* **Accept**: Approver indicates that the claim should be accepted and finalizes the claim. The Claim Status is changed to Accepted.

### Tags
Tags are user-created strings which can be applied to Claims to sort them into different categories. Tags are used in many electronic services to the same end. For example, YouTube describes tags as "descriptive keywords you can add to your video," while StackOverflow describes them as "a keyword or label that categorizes your question with other, similar questions."

**Sources**:
* https://support.google.com/youtube/answer/146402
* http://stackoverflow.com/help/privileges/create-tags

---

# Technical Terms
Terms specific to system development.

- ***Backend Storage***: Model data storage local to phone.
- ***Remote Storage***: Model data storage on ElasticSearch servers.