## Why do TDD? Isn’t writing unit tests after I write the code sufficient?

Writing tests after is typically not sufficient for several reasons:
1. the tests never get written
1. if they are written it is so far after the code was written that minimal effort is expended to the test - dev just wants to get it done
1. test written after the code are testing that the code _you_ wrote is correct; which is different than testing that you wrote the code _correctly_. TDD is a design effort which results in the right code, that is well tested.

The value of TDD is that by default it provides adequate test coverage, such that at a later time other developers can confidently modify the code without the fear of breaking working functionality. 

## I have analysts to write the requirements so why should I do BDD? 

BDD is not for you, it is for the whole team to communicate and collaborate on what they're building.

## We find it difficult to sustain a testing pipeline. The tests take too long to run. The test are not kept up to date.

Your organization must invest in testing knowledge and infrastructure!

## We have an application written 16-years ago. Some of the frameworks are no longer supported so it is a candidate for a rewrite. Our plan is to use BDD to automate the entire current user interface. Then we can ...