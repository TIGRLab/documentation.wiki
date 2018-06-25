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