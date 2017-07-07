We will explore the benefits of software development combining Behavior-Driven Development (BDD) and Test-Driven Development (TDD). We will explore converting an existing batch payroll application into a mobile web app, in a manner showing that it is possible to deliver tested code.

## Where do I get more information on BDD and TDD?

Kent Beck and Dan North are the thought leaders behind the development of TDD and BDD,
respectively. Below are links to several articles that will provide excellent back story on both methodologies.

* [Testers in TDD teams](https://www.infoq.com/articles/testers-TDD-teams)
* [Notes on "Test-Driven Development by Example" by Kent Beck](https://stanislaw.github.io/2016/01/25/notes-on-test-driven-development-by-example-by-kent-beck.html)
* [Dan North on Behavior Driven Development](https://www.infoq.com/interviews/dan-north-bdd)
* [BDD IS LIKE TDD IF ...](https://dannorth.net/2012/05/31/bdd-is-like-tdd-if/)

## Problem Statement

We will create an open-source project to expose the benefits of software development combining a BDD and TDD workflow. We will explore converting an existing batch payroll application into a mobile web app,
in a manner showing that it is possible to deliver on client expectations with high quality tested code.

## Existing Application (hypothetical)

The existing application is based on Bob Martin's Payroll Case Study, as detailed in Agile Software Development - Principles, Patterns and Practices. We have taken liberty to reimagine the Bob Martin case study as follows:

1. it is a java application
1. business logic library was written in 2004 to support a fat client desktop application.
1. payroll records are formatted as XML
1. there were no unit tests in the 2004 application
1. tests were 100% manual
1. in 2008, the business logic code was extracted and used to power a Spring MVC web app
1. the Spring MVC rewrite has about 15% unit test coverage; unit tests were written after code and are viewed as not beneficial (ie getters and setters)

## Requirements for the Mobile Web App

This company has employees that are in the field 100% of the time and must come into the office, after hours, to fill out timesheets and other payroll information. The company wants a Self-Service Payroll Portal to support their mobile workforce.

The mobile web app enables employees to quickly and easily access timesheets, pay slips, vacation time, sick time and other important information anytime, anywhere and from any mobile device. It should include these features:

1. user authentication
1. role based authorization
1. real time data entry
1. data validation
1. audit logging
1. enter timesheets
1. view status of vacation time, sick time
1. historical view of timesheets and payslips
1. developed using BDD/TDD first
1. modern architecture and language: RESTful API, JavaScript / node

## Features for Release 2

1. parameter driven deductions
1. interface to transmit payroll data to Quickbooks Pro
1. full legislative compliance
1. multi-company and location support
1. multi pay group and pay cycle

## History of the Payroll System

![circa 2004](./assets/images/Payroll_mPayroll_2004.png)
![circa 2008](./assets/images/Payroll_mPayroll_2008.png)
![circa 2017](./assets/images/Payroll_mPayroll_2017.png)


## We suggested the development team use a BDD / TDD workflow

With the conversion of the legacy Batch Payroll System into a real-time mobile web app, it's time to consider a new way to think about not only development but the testing practices that will be utilized. We advised, "Develop it from the outside in, using tests to express the desired behaviors. Write the tests first and then write the code".

And BDD is all about opportunities to improve communication. The purpose of writing down examples (i.e. scenarios) in everyday human language is to make things clearer, reduce ambiguity, and most importantly encourage conversations between developers, testers, business experts, and anyone else involved in the project. This allows everyone to agree on the thing we are building, what is the right thing to build.


## We received lots of Excuses at the suggestion of TDD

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

## Why ... How, BDD and TDD

Clearly the above responses are examples of broad organizational dysfunctions. In this presentation we discuss and demonstrate developing from the outside-in using the software engineering practices of Behavior-Driven Development and Test-Driven Development. Clearly the above responses are examples of broad organizational dysfunctions. In this presentation we discuss and demonstrate developing from the outside-in using the software engineering practices of Behavior-Driven Development and Test-Driven Development. The result of combining BDD and TDD is healthy code with well aligned tests that accurately implement business behaviors.

Read More: [Why ... How, BDD and TDD](https://github.com/grellinger/payroll/wiki/2---Why-...-How,-BDD-and-TDD)

## Getting started

Visit our quick-start guide for setting, using and contributing to mpayroll.

More: [Setup for mPayroll](https://github.com/grellinger/payroll/wiki/3:---Setup-for-mPayroll)
