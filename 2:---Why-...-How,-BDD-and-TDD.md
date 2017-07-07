Clearly the responses are examples of broad organizational dysfunctions. We suggest opportunities to overcome these dysfunctions by approaching development from the outside-in, using the software engineering practices of Behavior-Driven Development and Test-Driven Development. The result of combining BDD and TDD is healthy code with well aligned tests that accurately implement business behaviors.

## BDD ...Why

* Use BDD because the feature/system will get tested! We've all seen examples of projects that are behind schedule where the first thing to be cut is testing. This is unlikely to occur if you start with gathering behaviors of a feature and express those behaviors as tests.

* Using behavioral tests to guide (drive) development provides verification that you're building the right feature and not just that the code is correct.

* Expressing the behavior of the feature in business languages helps to express that you are building the right feature to fulfill a business need.

* BDD helps the business to understand and communicate to the cross-functional team the value of the feature/product and that it fulfills a business need.

* BDD is an asset to aid collaboration and conversations between departments, business and technology.

    * Gain clarification on scope.


## TDD ...Why

* TDD makes testing a development activity, requiring you to determine "Correct" behavior before you write the code

    * Motivates us to communicate among stakeholders, QA, users and management to find consensus and expose challenges

* TDD helps us avoid design decisions that would make our software difficult to change and test

*   We are testing before we develop the code, so we chose designs that work for our testing needs

*   Practicing TDD we tend to create small classes, with small interfaces, and simple implementations

* TDD leads us to better Object-oriented design

*   SOLID principles - hard to design for but are often a natural effect of TDD

*  The resultant body of comprehensive, executable tests is uniquely empowering

    * Confidence to undertake massive enhancements

    * Great ease testing next iterations of dependencies

    * Confidence to refactor down to the minimal code necessary; confidence to experiment with implementations

* In time it becomes a very satisfying and rewarding way to create software



Our team based workflow will be to first create a Collaborative Charter and then a Story Map. Next, from the Story Map we select the first slice of features to build.

## BDD and TDD ... How

BDD / TDD, applied successfully, combines the efforts of the whole team, business person, a test and software engineer, so consider this workflow. For each feature, first express its behavior in business language, then write a test to express the behavior, run it, watch it fail. Next, conceptualize a solution by either writing the actual code (if straight forward) and you're finish. Or in some situations you will solve implementing the behaviors by writing a small test of the implementation, run it and watch it fail, then write enough code to implement the behavior (make the test pass). Sound confusing? Sound hard? Let's examine this closer.

![BDD into TDD](./assets/images/BDD_into_TDD.png)

