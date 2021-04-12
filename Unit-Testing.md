# Unit Test
# Unittest — Unit testing framework
https://docs.python.org/3/library/unittest.html# 
# Overview
The unittest unit testing framework was originally inspired by JUnit and has a similar flavor as major unit testing frameworks in other languages. It supports test automation, sharing of setup and shutdown code for tests, aggregation of tests into collections, and independence of the tests from the reporting framework.

To achieve this, unittest supports some important concepts in an object-oriented way:
# Test fixture
A test fixture represents the preparation needed to perform one or more tests, and any associated cleanup actions. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process.
# Test case
A test case is the individual unit of testing. It checks for a specific response to a particular set of inputs. unittest provides a base class, TestCase, which may be used to create new test cases.
# Test suite
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
# Test runner
A test runner is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests.
# Basic Example
The unittest module provides a rich set of tools for constructing and running tests. This section demonstrates that a small subset of the tools suffices to meet the needs of most users.
  Here is the example:

<img width="963" alt="Unit_Test_1" src="https://user-images.githubusercontent.com/80451777/114368359-2d79e280-9b9f-11eb-81bd-0899c3ad297d.png">
      
# Usage
* Import unittest
* Test name must start with test_
* From terminal run command: python file_name.py
# Testing these methods:
   
  
    def add(x, y):
      
    return x + y


   
    def subtract(x, y):
     
       return x - y

 
    def multiply(x, y):
       return x * y


      def divide(x, y):
       if y == 0:
             raise ValueError('Can not divide by zero!')
          return x / y
# Test Class
  <img width="960" alt="Unit_Test_2" src="https://user-images.githubusercontent.com/80451777/114368423-379be100-9b9f-11eb-87c4-c46f8d78a03c.png">


