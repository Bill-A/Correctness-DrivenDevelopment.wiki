#### Why do TDD? Isn’t writing unit tests after I write the code sufficient?

Writing tests after is typically not sufficient for several reasons:
1. the tests never get written
1. if they are written it is so far after the code was written that minimal effort is expended to writing the test - dev just wants to get it done
1. test written after the code are testing that the code _you_ wrote is correct; which is different than testing that you wrote the code _correctly_. TDD is a design effort which results in the right code, where _well tested_ is a beneficial by-product.

The value of TDD is that by default it provides adequate test coverage, such that at a later time other developers can confidently modify the code without the fear of breaking working functionality. 
***
#### I have analysts to write the requirements so why should I do BDD? 

BDD is not for you, it is for the whole team to communicate and collaborate on what they're building.
***
#### We find it difficult to sustain a testing pipeline. The tests take too long to run. The test are not kept up to date.

Your organization must invest in testing knowledge and infrastructure!
***
#### We have a rather old java application where the UI was developed with Apache Struts 1 (which is no longer supported). We plan to rewrite the UI while maintaining the backend services. Our roadmap is to use BDD to describe the functionality of the  entire current UI. Then, we feel safe to re-write the front-end knowing that the BDD (feature tests) will provide feedback that we have successfully implemented all the features.

Hmmm .... First, using BDD is a great idea. But, you're using it incorrectly. Instead of profiling the behavior of the current UI, I would suggest that you profile the behavior of the desired (new) UI. The BDD (feature tests) will run against the existing back-end services and __**drive**__ the implementation of the new UI code.

#### Three questions that I encountered while developing this project.

 1. How do I use what you've created?
* This is an open-source project to expose the benefits of software development combining BDD (Behavior-Driven Development) and TDD (Test-Driven Development). I'm happy to engage your organization in a lunch-and-learn ("free") to discuss BDD / TDD and how it can result to successful product delivery.

 2. My business users cannot code the step definitions so we abandoned BDD.
* Well ... the business is not on the team to serve as a coder; they are there to provide product vision.
 3. Why aren't you mocking out accesses to the DB.
* In classical TDD we use tests to inform our design and development. The goal of TDD is not test automation, it is however a beneficial by-product.
