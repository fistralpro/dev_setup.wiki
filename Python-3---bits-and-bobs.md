* variables are camel_case

# unittest

import unittest into your python file  
then call your file (which has been prepended or appended with test_)  
`python3 test_my_application.py`  

# code coverage 
## Option 1 - Coverage
install code coverage tool  
`pip install coverage`  
run the coverage test and generate .coverage file  
`coverage run test_gilded_rose.py`    
format coverage file as html  
`coverage html -d coverage_html`  

## Option 2 - Approval Tests (use when tests are incomplete and code is live!)
This doesn't cover every base, but it gives you a reasonable first stab
install pytest, coverage and approval  
`pip install pytest pytest-mock pytest-cov pytest-approvaltests`    

`pytest --approvaltests-use-reporter='PythonNative'`  

run the whole tests with  
`(coverage run --branch test_gilded_rose.py ) -and (coverage html -d coverage_html)`  
you can then check the coverage in the html file  (amend the *.approved.txt file to match the output - including whitespace)