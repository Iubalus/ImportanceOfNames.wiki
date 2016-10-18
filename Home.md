# The Importance of Names

##Purpose
The purpose of this example is to show how difficult it is to work in an environment where names are misleading or cryptic. This is meant to be a sort of "legacy" simulator. Unit tests have been provided for the code examples. Their presence helps illustrate how having unit tests can create an environment in which even cryptic code is not unmanageable.

## Resources

### "Legacy" Naming Scheme
The "legacy" naming scheme is determined as follows
- Classes, Methods, and variables are named _0 through _n in order of creation picking the lowest n available at the time

### Content of Example
This example includes 4 files.
- ScorableTest.java
 - Example of the functional code using more traditional names.
- _0.java
 - Example of the functional code using "misleading" names
- ScorableTestTest.java
 - Test checking ScorableTest is functional
- _0Test.java
 - Test checking _0 is functional (identical to ScorableTestTest but for _0)

##Procedure
- Examine _0.java.
 - Attempt to discern _0.java's purpose.
- Make a copy of _0Test.java
- Create your own _0.java
 - Add the necessary methods to allow the test to compile
- Using the "legacy" naming scheme and the provided unit tests, attempt to make your version of _0.java pass the tests.

- If you do not understand what _0 is supposed to do, examine ScorableTest.java
 - Attempt to discern ScorableTest.java's purpose.
- If you successfully made your version of _0.java pass the test create a copy of it (otherwise download my copy)  and rename this copy to ScorableTest.java
 - Adjust method names so that the unit tests pass
- Using the naming convention you are comfortable with (preferably java's) refactor the code so that it is readable and passes the unit tests.
 
- Ask the following questions
 - Without the unit tests, was it clear what the "legacy" code was doing?
  - Would you have been comfortable writing tests around the legacy code?
 - Did you change any decisions made in the implementation when you were allowed to give appropriate names?
 - Did you find writing in the "legacy" code system difficult?
 - Were you confident during the refactoring process because of the presence of unit tests?
  - Would you have felt confident making changes without the presence of the unit tests?

## Final Word
Although this was an exercise in absurdity, this example is not far removed from the truth. Variable names can be cryptic or downright misleading. In some real life legacy code, names such as these may even be less harmful or cryptic. Due to code rot and long-lived projects with many people involved, names can drift to the point of being meaningless in portraying their intention. For instance a boolean `isCompliant` over a number of substantial code changes may come to mean `isNotEmpty`. For occasions such as this where the meaning no longer has any relation to the intention, the variable may as well be named `_0`
 
I hope this exercise was useful for showing how names in the face of meaningless names, a set of unit tests can act as a support for maintaining and refactoring away cryptic or misleading code.
