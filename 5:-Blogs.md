# Getting Started with BDD and TDD!
# Features
The team, comprised of testers, analyst, business stakeholders and developers, met to discuss the functionality for exposing the batch payroll application to the network. Herein are the **discussion** notes and the features **distilled** from those notes. 

### Notes
The batch payroll application is exposed to the network via a RESTful API wrapper enabling the following access:   

**C**reate Employee: **POST** - insert data on a resource

**R**ead Employee: **GET** - get a resource

**U**pdate Employee: **PUT** - update a resource

**D**elete Employee: **DELETE** - delete a resource


API Name: mPayroll
Address: http://Correctness-DrivenDevelopment/api_mpayroll/employee
Data format: application/json

| Resource      | Methods                | URI                                        | Description                       |
| ------------- |:----------------------:| ------------------------------------------:|-----------------------------------|
| employee      | GET, POST, PUT, DELETE | http://*/apimpayroll/employees/:id         |Info about employee. ':id' optional. 


 


mPayroll is a RESTful API that receives 'request' from Applications, Browsers, Mobile Devices and then calls a legacy java code.
![circa 2017](https://github.com/Bill-A/Correctness-DrivenDevelopment/blob/master/public/assets/images/Payroll_to_mPayroll_2017_V4.png)



The initial feedback is that the features contain too much implementation detail. The team will revise.

    Feature: Payroll Admin needs access to mpayroll service
    
      Scenario: Is the mpayroll service is available
        When I ping the mpayroll URL
        Then The result is Success ('200')

    Feature: Payroll Admin adds a new employee to the mPayroll system

        Scenario: Add a new hourly employee
            When I request to add a hourly employee to the system
            Then The result is Created ('201')

        Scenario: Add a new hourly employee
            When I request to add a hourly employee and system is not available
            Then The result is Not Found ('404')

        Scenario: Add a new salaried employee
            When I request to add a salaried employee to the system
            Then The result is Created ('201')

        Scenario: Add a new commissioned employee
            When I request to add a commissioned employee to the system
            Then The result is Created ('201')

    Feature: Payroll Admin reads employee(s) from the mPayroll system

        Scenario: Read an employee
            When I request to read an employee from the system
            Then The result is OK ('200')

        Scenario: Read an employee that does not exist
            When I request to read an employee that is not in the system
            Then The result is Not Found ('404')

        Scenario: Read a list of employees
            When I request to read a list of employees from the system
            Then The result is OK ('200')

    Feature: Payroll Admin updates an employee in the mPayroll system

        Scenario: Update an employee
            When I request to update an employee in the system
            Then The result is OK ('200')

        Scenario: Update an employee
            When I request to update an employee that is not in the system
            Then The result is OK ('204')

        Scenario: Update an employee that does not exist
            When I request to update an employee that is not in the system
            Then The result is Not Found (404)

    Feature: Payroll Admin deletes an employee from the mPayroll system

        Scenario: Delete an employee
            When I request to delete an employee in the system
            Then The result is OK ('200')

        Scenario: Delete an employee that does not exist
            When I request to delete an employee that is not in the system
            Then The result is Not Found ('404')



TODO  Feature: Payroll Admin approves a sales receipt for an employee in the mPayroll system

TODO  Feature: Payroll Admin processes a union service charge for an employee in the mPayroll system




