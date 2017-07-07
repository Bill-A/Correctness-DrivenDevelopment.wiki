
## We suggested the development team use a BDD / TDD workflow

With the conversion of the legacy Batch Payroll System into a real-time mobile web app, it's time to consider a new way to think about not only development but the testing practices that will be utilized. We advised, "Develop it from the outside in, using tests to express the desired behaviors. Write the tests first and then write the code".

And BDD is all about opportunities to improve communication. The purpose of writing down examples (i.e. scenarios) in everyday human language is to make things clearer, reduce ambiguity, and most importantly encourage conversations between developers, testers, business experts, and anyone else involved in the project. This allows everyone to agree on the thing we are building, what is the right thing to build.


## We received lots of Excuses at the suggestion of adopting a BDD / TDD workflow

### Developers:

* "These is no time to write test cases"
* "There's no project time allocated to perform unit testing"
* "It is difficult keeping unit tests up to date"
* "Deadlines (The DATE) prohibit good testing"
* "Challenging to know that code is thoroughly tested"
* "Testers are unfamiliar with coding. They only do manual. They have no visibility into the code operation."
* "Challenges with early prototyping"
* "Legacy applications are fragile and difficult to change"
* "Getting viable test data is difficult"
* "Business test cases vs code test cases (translation: Testing Business Facing vs Code Facing)"
* "We'll write unit tests, but after we write the code and only if we have time"

### Testers:

* "We're told that Automating Acceptance Testing could be beneficial, but we don't code and we don't work closely with the developers."

### Senior Management:

"These dates are important to our business; we're committed to them.  And yes, we see the need for change but planning for it takes too much time."



Clearly the above responses are examples of broad organizational dysfunctions. We suggest opportunities to overcome these dysfunctions by approaching development from the outside-in, using the software engineering practices of Behavior-Driven Development and Test-Driven Development. We will demonstrate that the result of combining BDD and TDD is healthy code with well aligned tests that accurately implement business behaviors.

## BDD ...Why

* Use BDD because the feature/system will get tested! We've all seen examples of projects that are behind schedule where the first thing to be cut is testing. This is unlikely to occur if you start with gathering behaviors of a feature and express those behaviors as tests.

* Drives collaboration and communication between business and developers.

* Provides a common language for the whole-team to understand what is being developed.

* Allows Business to have quantitative insight on the progress of development.

* Provides business the answer to the question, “What can the software do?” 

* Enables the design of interfaces to be explored (experimented upon) early on.


## TDD ...Why

* Improves technical architecture - SOLID Principles come for free

* Results in the least amount of code possible to get the job done

* Software built from a process of constant incremental change is easy to change later

* Fosters collaboration and transparency among developers, QA, immediate business stakeholders and management

* In time it becomes a very satisfying and rewarding way to create software



Our team based workflow will be to first create a Collaborative Charter and then a Story Map. Next, from the Story Map we select the first slice of features to build.

## BDD and TDD ... How

BDD / TDD, applied successfully, combines the efforts of the whole team, business person, a test and software engineer, so consider this workflow. For each feature, first express its behavior in business language, then write a test to express the behavior, run it, watch it fail. Next, conceptualize a solution by either writing the actual code (if straight forward) and you're finish. Or in some situations you will solve implementing the behaviors by writing a small test of the implementation, run it and watch it fail, then write enough code to implement the behavior (make the test pass). Sound confusing? Sound hard? Let's examine this closer.

![BDD into TDD](https://github.com/Bill-A/Correctness-DrivenDevelopment/blob/master/public/assets/images/BDD_into_TDD.png?raw=true)

## Where do I get more information on BDD and TDD?

Kent Beck and Dan North are the thought leaders behind the development of TDD and BDD,
respectively. Below are links to several articles that will provide excellent back story on both methodologies:
* [Testers in TDD teams](https://www.infoq.com/articles/testers-TDD-teams)
* [Notes on "Test-Driven Development by Example" by Kent Beck](https://stanislaw.github.io/2016/01/25/notes-on-test-driven-development-by-example-by-kent-beck.html)
* [Dan North on Behavior Driven Development](https://www.infoq.com/interviews/dan-north-bdd)
* [BDD IS LIKE TDD IF ...](https://dannorth.net/2012/05/31/bdd-is-like-tdd-if/)