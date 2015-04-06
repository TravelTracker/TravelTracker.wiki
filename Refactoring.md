One kind of refactoring JDeodorant was to shrink some of our methods. Specifically, Braedy refactored the following piece of code in the list adapter for expense items:
https://github.com/CMPUT301W15T07/TravelTracker/commit/bb9695db9381a0493de5b884905cad4eb85991d5?diff=split

Previously, the `getView()` method did all the work of setting up the view and returning it. As of this commit, the work is split into many smaller functions. Now the flow of the code in `getView()` is more clear. As well, if we wanted to subclass ExpenseItemsListAdapter to display data differently, we could override those smaller functions. Currently the functions are all private because we don't anticipate any subclasses, but this would be a trivial change.

---

Another example of refactoring was implemented by Stuart in this commit:
https://github.com/CMPUT301W15T07/TravelTracker/commit/5c16eaad51ebf500cf59560c2263f8a6d93c5963?diff=split

For the sake of consistency, any code which starts a new activity was split out to a separate method starting with "launch." The activities can now be started from multiple places with the same behaviour, and it is clear what the functions are doing from their names.

---

JDeodorant suggested quite a few changes that we chose not to implement. Its Feature Envy tool recommended refactoring many of our adapter classes and moving their functionality to the classes they adapt, such as moving the `setName(...)` function from `ClaimAdapter` to `Claim`. We decided not to do this, as the adapter class is intended to be the bridge between two classes and that function is used to interface between the two. `Claim` should not be aware of the `TextView` displaying its information, but it makes sense for `ClaimAdapter` to be aware of both `Claim` and `TextView`. As a result, the function must remain in `ClaimAdapter`.