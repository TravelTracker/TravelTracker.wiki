One kind of refactoring JDeodorant was to shrink some of our methods. Specifically, Braedy refactored the following piece of code in the list adapter for expense items:
https://github.com/CMPUT301W15T07/TravelTracker/commit/bb9695db9381a0493de5b884905cad4eb85991d5?diff=split

Previously, the `getView()` method did all the work of setting up the view and returning it. As of this commit, the work is split into many smaller functions. Now the flow of the code in `getView()` is more clear. As well, if we wanted to subclass ExpenseItemsListAdapter to display data differently, we could override those smaller functions. Currently the functions are all private because we don't anticipate any subclasses, but this would be a trivial change.

