## Project Part 3 (Feb. 14 - Feb. 23)
### Roadmap
[**Feb. 17**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P3%20-%20UML%20Diagram)
Initial completed UML diagram of the app. Any concerns with the UML should be raised before the 18th.

**Feb. 18**
After this point, we will avoid major changes to the UML diagram so that implementation can start.

[**Feb. 23**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P3%20-%20Skeleton%20Code)
Skeleton code of the offline portion of the model, including classes and method stubs. Some code can probably be reused from our solo assignments.


## Project Part 4 (Feb. 24 - Mar. 16)
In this part of the project, we will implement basic functionality for Claimant and Approver. Data will only be stored locally on the user's phone.

### Use cases to implement
* [UC.CreateExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/3)
* [UC.EditExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/4)
* [UC.SubmitExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/28)
* [UC.ApproveExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/21)
* [UC.ReturnExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/20)
* [UC.AddCommentToExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/18)
* [UC.ViewExpenseClaimClaimant](https://github.com/CMPUT301W15T07/TravelTracker/issues/14)
* [UC.ViewExpenseClaimApprover](https://github.com/CMPUT301W15T07/TravelTracker/issues/13)
* [UC.DeleteExpenseClaim](https://github.com/CMPUT301W15T07/TravelTracker/issues/10)
* [UC.CreateExpenseItem](https://github.com/CMPUT301W15T07/TravelTracker/issues/19)
* [UC.ViewExpenseItem](https://github.com/CMPUT301W15T07/TravelTracker/issues/23)
* [UC.EditExpenseItem](https://github.com/CMPUT301W15T07/TravelTracker/issues/16)
* [UC.DeleteExpenseItem](https://github.com/CMPUT301W15T07/TravelTracker/issues/17)
* [UC.ListExpenseItems](https://github.com/CMPUT301W15T07/TravelTracker/issues/22)
* [UC.ListExpenseClaimsApprover](https://github.com/CMPUT301W15T07/TravelTracker/issues/12)
* [UC.ListExpenseClaimsClaimant](https://github.com/CMPUT301W15T07/TravelTracker/issues/11)
* [UC.LoginNewUser](https://github.com/CMPUT301W15T07/TravelTracker/issues/44)
* [UC.LoginExistingUser](https://github.com/CMPUT301W15T07/TravelTracker/issues/43)

### Roadmap
[**Feb. 27**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P4%20-%20Code%20Review%201)
Code review. Go over the current code base and make sure that style is consistent and Javadoc is being used properly.

[**Mar. 6**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P4%20-%20Test%20Fixture%20for%20ElasticSearch)
Test fixture for ElasticSearch. We should have an interface in place which "pretends" to be ElasticSearch, but actually just stores files locally.

[**Mar. 13**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P4%20-%20Code%20Review%202)
Code review. Go over the current code base and make sure that style is consistent and Javadoc is being used properly.


## Project Part 5 (Mar. 17 - Apr. 7)
In this part of the project, we will complete the application. This includes online storage and synchronization, tags and receipt photos.

### Use cases to implement
* [UC.PhotographReceipt](https://github.com/CMPUT301W15T07/TravelTracker/issues/29)
* [UC.ViewPhotographReceipt](https://github.com/CMPUT301W15T07/TravelTracker/issues/30)
* [UC.DeletePhotographReceipt](https://github.com/CMPUT301W15T07/TravelTracker/issues/31)
* [UC.FilterClaimsByTag](https://github.com/CMPUT301W15T07/TravelTracker/issues/32)
* [UC.ManageTags](https://github.com/CMPUT301W15T07/TravelTracker/issues/33)
* [UC.CreateTag](https://github.com/CMPUT301W15T07/TravelTracker/issues/34)
* [UC.EditTag](https://github.com/CMPUT301W15T07/TravelTracker/issues/35)
* [UC.DeleteTag](https://github.com/CMPUT301W15T07/TravelTracker/issues/36)

**Carried over from part 4**
* Any unimplemented test cases

**Added Mar. 23**
* Geolocation functionality (no corresponding use cases yet)

### Roadmap
[**Mar. 27**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P5%20-%20Elasticsearch%20Integration)
Functioning ElasticSearch integration (both server- and client-side).

**Mar. 28**
Refactoring should start here. "Run the JDeodorant tool for suggesting potential refactorings in your design. Consider Implementing the refactorings (as deemed reasonable), and describe some of the refactorings (done and not done) in a separate page in your team wiki. At least 1 reasonable paragraph must be provided on the wiki."

[**Apr. 5**](https://github.com/CMPUT301W15T07/TravelTracker/milestones/P5%20-%20Code%20Review%203)
Go over the current code base and make sure that style is consistent and Javadoc is being used properly.

**Apr. 6**
Power use estimation.
Reuse statement. "Document instances of software reuse. Give proper credit to the original developers. Obtain approval for the use of third-party libraries as appropriate. Enter this information in your team wiki."

**Apr. 7**
Project presentation (using a branch that isn't in the middle of being refactored). This will probably happen in the last lab, though we haven't been told the exact date. "Provide an engaging live demo. Do not play your demo video with audio. If it has audio, talk over it. Make sure your presentation is LIVE."

## Future iterations
* **Improved error handling.** Most data retrieval errors are currently handled by displaying a toast. Some cases may be better handled by reattempting (possibly silently).
* **Smarter server polling.** Currently, our client takes a naive approach and polls everything whenever it polls the server. A better approach would be have the server alert clients to which files have been updated.
* **Reduced calls to `getAllX()`** We often have to retrieve the full list of some set of objects, then filter client-side. It would be more bandwidth-efficient to do so server-side.
* **Improve handling of user accounts.** Identity theft is very easy with no passwords, and users with the same name also have to share an account. Adding account creation and passwords would improve both of these issues.