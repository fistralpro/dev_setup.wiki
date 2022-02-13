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
install code coverage tool    
`pip install pytest-approvaltests`    
set reporter  
`pytest --approvaltests-use-reporter='PythonNative'`  

