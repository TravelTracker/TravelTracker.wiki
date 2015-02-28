# Official General Style Guide
The project members have agreed to abide by the style guide set out in the [Google Java Style Guide](https://google-styleguide.googlecode.com/svn/trunk/javaguide.html).
If you have any questions and can't find an answer please ask or notify other team members so that it can be standardized.

# Extra Style
Any cases deemed exceptional or that are not defined in the Google Java Style Guide but are relevant are defined here.

## Anonymous, Inner, or Standalone Classes
Please follow this guide when in doubt about when to use each. (Discussed in issue [#9](https://github.com/CMPUT301W15T07/TravelTracker/issues/9).)
  1. If there is an opportunity for code reuse -> Standalone class
  2. If there is more than one method to implement -> Nested class
  3. If readability will be hampered using an Anonymous class -> Nested Class
  4. If the number of lines in the Anonymous class exceeds 5 lines -> Nested Class
  5. Use an Anonymous class

## Javadoc Style
Please follow this guide when in doubt about Javadocs. (Discussed in issue [#9](https://github.com/CMPUT301W15T07/TravelTracker/issues/9).)
  1. All Public Methods (except getters/setters)
    * params
    * returns
    * description if method name isn't enough
  2. Important/Often Used Private Methods
    * params
    * returns
    * description if method name isn't enough
  3. Attributes
    * description

## Component ID Naming Scheme
Since every view ID is placed into the global `R.id` namespace it has been agreed that IDs should be manually namespaced using their parent activity's name (exclude "activity"), formatted in camelCase, and suffixed by their type. This means that a `TextView` in the `ClaimInfoActivity` activity should have the ID `claimInfoTextView` or `claimInfoUsefulNameTextView` if there is a need to differentiate. Please keep the prefix consistent. (Discussed in issue [#41](https://github.com/CMPUT301W15T07/TravelTracker/issues/41).)

## Listeners Over XML For Callbacks
It has been agreed that listeners provide better organization and readability over specifying button (or similar) callback methods. (Discussed in issue [#40](https://github.com/CMPUT301W15T07/TravelTracker/issues/40).)

## Use XML For Strings
All possible strings should be placed into the strings.xml. No strings should be hard coded. The strings.xml file should also remain neatly sorted. First by activity if used in xml or by class if used dynamically. Use best judgement on the organization of them within each category. ((Discussed in issue [#42](https://github.com/CMPUT301W15T07/TravelTracker/issues/42).)