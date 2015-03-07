# 07/03/2015
aff3877b451072a6f62f7469f4e813cf883ebaf8
Commit [aff3877b451072a6f62f7469f4e813cf883ebaf8] A simple, naive implementation of icalc only capable of evaluation expressions with the '+' operator. It's barely usable in this form.

The test_icalc.py module contains unit tests for icalc. This is your introduction to unit tests, I'm guessing you know nothing about unit tests. In very simple terms, unit tests are separate codes you write to test the logic in your main application code. For instance for icalc the main application codes are in icalc.py and it's tests codes are in test_icalc.py. Though icalc can't be run and used from the command-line, I can still build the parts of it which performs the evaluation and test that it actually works well before adding in codes that makes it usable from the command-line.

