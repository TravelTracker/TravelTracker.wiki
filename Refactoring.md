One kind of refactoring JDeodorant was to shrink some of our methods. Specifically, Braedy refactored the following piece of code in the list adapter for expense items:
https://github.com/CMPUT301W15T07/TravelTracker/commit/bb9695db9381a0493de5b884905cad4eb85991d5?diff=split

Previously, the `getView()` method did all the work of setting up the view and returning it. As of bb9695db9381a0493de5b884905cad4eb85991d5, 