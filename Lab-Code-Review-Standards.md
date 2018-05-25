Code merged into our major repositories (datman and the dashboard currently) should undergo a code review before being merged in. This page describes the standards that pull requests should try to adhere to and things that reviewers should look out for when performing a code review.

# Code Review Checklist
Code merged into our repositories should...
  * [Match the lab coding style](#coding-style)
  * [Have adequate test coverage](#test-coverage)
  * [Should include adequate documentation / update documentation as changes are made](#documentation-requirements)
  * [Should be as readable as possible](#readability)
  * [Should not introduce new dependencies without valid reasons](#new-dependencies)
  * [Should try not to duplicate functionality](#reducing-duplication)

## Coding Style
At the most basic level, new code should try to match python's PEP8 style guide [found here.](https://www.python.org/dev/peps/pep-0008/) A lot of our older code currently does not match the standard. If a pull request is updating or adding a bug fix for some old code that does not, please ensure that you update the surrounding code to comply with PEP8 standards.