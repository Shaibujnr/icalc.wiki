# 07/03/2015
**Commit jnrshb/icalc@aff3877b451072a6f62f7469f4e813cf883ebaf8**

A simple, naive implementation of icalc only capable of evaluation expressions with the addition '+' operator. It's barely usable in this form.


**Commit jnrshb/icalc@92c836db9fa630c87aefe3a416791cfab676e9fb**

Support for the subtraction '-' operator was added in a very 'hacky' manner; though it works for simple expressions having the '+' and/or '-' operators and passes the unit test, it's not a decent implementation. All unit tests (checking logic for '+' and '-' evaluations) pass; using it as a safety net I'd refine the expression evaluation codes to make it more appropriate, with error checks and all with an eye towards support for easy extension to support the multiplication '*' and division '/' operators.

Note that in both commits, all operands are converted to integer. :-(


**Unit Testing**

The test_icalc.py module contains unit tests for icalc. This is your introduction to unit tests, I'm guessing you know nothing about unit tests. In very simple terms, unit tests are separate codes you write to test the logic in your main application code. For instance for icalc the main application codes are in icalc.py and it's tests codes are in test_icalc.py. Though icalc can't be run and used from the command-line, I can still build the parts of it which performs the evaluation and test that it actually works well before adding in codes that makes it usable from the command-line.


**Hint**
The simplest code which would successfully evaluate all expressions as is possible using the python interactive prompt is: `eval(expr)` for example `eval('2+3 * (7**11) / 22')`
