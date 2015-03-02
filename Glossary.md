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

### Currency
The type of money used to pay for an Expense. Possible values are:
* CAD
* USD
* EUR
* GBP
* CHF
* JPY
* CNY

**Sources**:
* http://dictionary.reference.com/browse/currency

### Receipt (Photo)
A photograph providing written proof of a payment which may be attached to an Expense.

**Sources**:
* http://en.wikipedia.org/wiki/Receipt

### User
A user is "anyone who uses a computer or network service," such as this app.

**Sources**:
* http://en.wikipedia.org/wiki/User_(computing) - February 9th, 2015

### Role
What the User is currently acting as. Either Claimant or Approver. A Role is used to define what permissions the User has, including what they are able to see and do.

**Sources**:
* http://www.inmotionhosting.com/support/edu/phpbb/managing-permissions/edit-roles - March 1st, 2015
* http://codex.wordpress.org/Roles_and_Capabilities - March 1st, 2015

### Claimant
A User who creates and edits Claims.

**Sources**:
* http://dictionary.reference.com/browse/claimant - February 9th, 2015

### Approver
A User approves Claims. In this specific app, Approvers take Response Actions and leave Approver Comments on Claims (see the App-Specific Terms section).

**Sources**:
* http://dictionary.reference.com/browse/approver - February 9th, 2015

---

# App-Specific Terms
Terms which have a specific meaning within the context of TravelTracker. These terms are mostly used internally to distinguish specific concepts.

### Approver Comment
The message attached to a Claim by an Approver which may include accounting details or a reason for approval/disapproval.

**Sources**:
* http://dictionary.reference.com/browse/comment - February 9th, 2015

### Response Action
The action that designates the state transition for the Claim being acted on by an Approver. The two possible actions are:
* **Return**: Approver indicates that claim should not be accepted and allows the Claimant to edit the claim. The Claim Status changes to Returned.
* **Accept**: Approver indicates that the claim should be accepted and finalizes the claim. The Claim Status is changed to Accepted.

**Sources**:
* http://dictionary.reference.com/browse/action - February 9th, 2015

### Tag
Tags are user-created strings which can be applied to Claims to sort them into different categories. Tags are used in many electronic services to the same end. For example, YouTube describes tags as "descriptive keywords you can add to your video," while StackOverflow describes them as "a keyword or label that categorizes your question with other, similar questions."

**Sources**:
* https://support.google.com/youtube/answer/146402
* http://stackoverflow.com/help/privileges/create-tags

### Category
The kind of goods or services for which an Expense was paid. Sometimes referred to as an "expense type." Their main differences from Tags are that the possible Categories are predefined and that they are applied to Expenses rather than Claims. Possible categories are:
* Air fare
* Ground transport
* Vehicle rental
* Private automobile
* Fuel
* Parking
* Registration
* Accommodation
* Meal
* Supplies

**Sources**:
* http://umanitoba.ca/admin/financial_services/media/Guest_and_Student_Travel_Form_2014.pdf
* http://www.freeagent.com/support/kb/expenses/expense-types-and-explanations

### Claim Status
The state of a Claim which determines how Users can interact with it. See the [[Claim States Diagram]] for a diagram of the state transitions.

The different states are:
* **In Progress**: The Claim has not been submitted yet, and its data and Expenses can only be edited by its Claimant.
* **Submitted**: When a Claimant Submits a Claim, it becomes Submitted. The Claimant can no longer edit the Claim's data and Expenses (except for its Tags). Any Approver aside from the Claimant him/herself can now view and act on the Claim.
* **Returned**: When an Approver Returns a Claim, it becomes Returned. This state behaves like the In Progress state, except that the Claim may now include Approver Comments.
* **Approved**: When an Approver Approves a Claim, it becomes Approved. The Claim's data and Expenses can no longer be changed by anybody (except for its Tags).

---

# Technical Terms
Terms specific to system development.

* **Data Source**: An interface that provides access to data. Whether the data is provided from Backend Storage, Remote Storage, both, or neither (generated at runtime) is up to the implementation of the data source.
* **Backend Storage**: Model data storage local to phone.
* **Remote Storage**: Model data storage on ElasticSearch servers.

**Sources**:
* https://eclass.srv.ualberta.ca/pluginfile.php/1889237/mod_resource/content/1/06-Testing.pdf
* http://searchdatacenter.techtarget.com/definition/back-end
* https://technet.microsoft.com/en-us/library/cc759742%28v=ws.10%29.aspx#w2k3tr_rss_what_phzf