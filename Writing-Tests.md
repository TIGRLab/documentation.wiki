This page describes how to write unit tests, with code examples written in python 2.7. 

## Setting up
It's good practice to store your tests close to your code, but separated into a 'tests' folder. Where you put this folder in your project is up to you though. In addition, you may want to install a library for mocks and a library for automated test discovery before you begin. In our lab, for Python 2.7, we use 'mock' and 'nose'. Nose is also available for Python 3 and 'mock' is built into unittest for Py3 (i.e. use unittest.mock instead of downloading an extra package). 

### Nose 
[Nose](http://nose.readthedocs.io/en/latest/usage.html) is a handy package (available in both Python2 and Python3) that will discover all of your tests, run them, and print a little report about the results. If you want to use it to help you test (we do for datman and the dashboard) there are some naming rules you should follow:

  1. Name your test scripts either starting or ending with 'test'. e.g. 'test_myscript.py' or 'myscript_test.py'.
  2. Name any test cases within the script either or starting or ending with 'test'.

These rules are also used by other automated test discovery packages (like pytest) so it's a good naming practice to use regardless of which tools you end up using. Nose will use these two hints to locate scripts that contain tests (in case you mix some non-test scripts in the same directory) and to tell the difference between tests and support functions/methods stored in these scripts.

There are a few ways to run tests with nose, shown below. Examples assume your current working directory is the one that contains your test folder. Otherwise, provide the path to the tests folder.

From the command line:
```
# Run all tests in the 'tests' folder
nosetests tests

# Run all tests in one test script
nosetests tests/test_myscript.py


# Run a single test

# If your test is a function
nosetests tests/test_myscript.py:test_function_name

# If your test is a method
nosetests tests/test_myscript.py:TestClass.test_method_name
```

### Mock
Mock ([Python 2 docs](http://www.voidspace.org.uk/python/mock/), [Python 3 docs](https://docs.python.org/3/library/unittest.mock.html)) and other packages like it allow you to test without having to worry about what the surrounding environment looks like. By this I mean that if your code tries to read something from a file stored somewhere, connect to the internet, communicate with a database, or interact with anything else from outside of your code, a mock can help hide this and make testing easier by ensuring your tests don't require huge amounts of setup and don't fail for any reason other than something going wrong with your code. 

The downsides to mocks are that they can be difficult to understand conceptually, can make tests more complex / harder to read, and if you're not careful when you set them up your tests may not actually be testing what you think. Despite this, though, they make otherwise untestable code testable and are therefore worth the effort to use and learn.

## The Basics
When writing tests you should aim to show that your code is doing _what_ you expect it to do and not testing _how_ it is doing what it's doing. This means that ideally you should write your tests in a way that treats the function as a black box, caring only about inputs and outputs. If you learn to do this successfully, you should usually be able to write some tests before you've even written the code you're testing (this is how [test driven development works](https://en.wikipedia.org/wiki/Test-driven_development#Test-driven_development_cycle)). 

To use a simple example to illustrate this principle, imagine you intended to write a function called 'alphabet_sort' to sort a list of strings alphabetically. You expect your function to take a list of strings as input and return a sorted list of those same strings as output. Based on this, without ever having written any code for the function itself, you could write the following test:

```
import mypackage

def test_sort_function():
    # An unsorted test input
    input = ["zoo", "carrot", "apple", "frog"]

    # The list you would expect to get for that input if your sort function is working
    expected = ["apple", "carrot", "frog", "zoo"]

    # Call the function you want to test with your test input
    result = mypackage.alphabet_sort(input)

    # Check that the result is what you expect using an assertion
    assert result == expected    
```

The implementation of 'alphabet_sort' could be changed completely (there are tons of different sorting algorithms) without the test needing to be modified at all, because the test successfully captures what you _expect to happen_ rather than implementation details. The better you get at writing your functions in a way that lets them be treated as black boxes (and the better you get at keeping the implementation out of your tests), the easier it gets to write tests and the less time you will spend updating your tests when you update your code. However, sometimes the structure of the code requires your tests to 'know' something about the implementation in order to even write a test at all (e.g. when you must use a mock) making this impossible.

### Basic Test Structure
The simplest functions to test are the ones like 'alphabet_sort' from the example above: they take an input, return an output and are completely self contained. For these types of functions your tests will all have a similar format to the above example:   
    
* Create an input to test your function against  
* Create the expected output you would get if your function is working  
* Call the function to get the real result  
* Use an 'assert' statement to compare the real result against your expected result. 

Note that you can use your assert statement to assert that your result is NOT like some known bad case. Or anything else really. Assert only requires a boolean expression or a boolean value and will fail when it is given 'False' as a result.

### Edge Cases and Choosing the Input
Most of the skill in testing is figuring out what to use as the input. This is where edge cases come in. Figure out the 'range' of inputs your function might have to deal with and try to see boundary conditions that could trip your code up. For instance, with the alphabet_sort example it takes a list as input. What will the code do if the list is empty? What will the function do if something that is not a string is in the list? What will it do if it's given 'None' instead of a list, or an integer? The code doesn't have to survive all these edge cases, but it will have to have an answer for each, even if the answer is just 'raise an exception' and log the issue. 

Deciding where to draw the line for what your code should recover from is an important design decision and your test cases should act as documentation for what you've decided to do under these sorts of unusual circumstances. For alphabet_sort, for example, it may be decided that the code will only handle lists and ONLY lists of strings. In which case, you could ignore these other edge cases or even better write a test showing that your code raises a (hopefully descriptive) exception when they're encountered instead of doing something silly. So for example, the following tests could be added to the test cases for 'alphabet_sort':

```
def test_alphabet_sort_handles_empty_list():
    expected = []
    result = mypackage.alphabet_sort([])
    assert result == expected

# raises can be imported from nose.tools and will cause a test to pass when it 
# raises an exception of the type stated. Use 'Exception' to succeed when any exception
# at all is raised
@raises(Exception)
def test_alphabet_sort_raises_exception_when_list_of_mixed_types_given():
    input = ["bee", 123, "apple"]
    result = mypackage.alphabet_sort(input)

@raises(Exception)
def test_alphabet_sort_raises_exception_when_not_given_list():
    input = None
    result = mypackage.alphabet_sort(input)
```

## Test examples
### Testing functions that don't return output
### Testing with assertions
### Testing functions that call lots of other functions / resources
### Testing functions that read/write to files and other resources
### Testing functions with many arguments
### Testing functions with global variables