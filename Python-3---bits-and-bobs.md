* variables are camel_case  
* [PEP8](https://www.python.org/dev/peps/pep-0008/#package-and-module-names)

# code structure
```
├─ Workspace  
|  ├─ Include  
|  ├─ Libs  
|  ├─ Scripts  
|  ├─ src/my_app  
|  |            └─ my_app.py  
|  ├─ src/tests
|  |            └─ test_my_app.py  
├─ pyenv.cfg  
├─ readme.md  
└─ requirements.txt  
```

~to make the src/my_app accessible I add the following to the test file~   
~`import os, sys`~  
~`sys.path.insert(0, './src/my_app')   #<-- I don't like this`~    
__no need to do this, see [here](https://github.com/fistralpro/dev_setup/wiki/Python-Project-Setup) paying attention to setting PYTHONPATH and the package/class import__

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
`coverage run --branch test_gilded_rose.py; coverage html -d coverage_html`  
you can then check the coverage in the html file  (amend the *.approved.txt file to match the output - including whitespace)  

to overwrite the golden master  
`Copy-Item .\tests\my_applicationTest.test_update_quality.received.txt .\tests\my_applicationTest.test_update_quality.approved.txt`

Or to generate xml for coverage gutters extension
`coverage run --branch test/test_gilded_rose.py; coverage xml ` 


# requirements
## good
if no requirements.txt -> make one  
`pip freeze > requirements.txt`

if requirements.txt -> install it  
`pip install -r requirements.txt`

## better
use an module that scans the imports and makes an optimised one  
`pip install pipreqs`  
`pipreqs --force --encoding=utf-8 ./ `  <-- --force is optional

# PYTHONPATH
If you think the PythonPath isn't right (especially from within IDE) at the top of the .py file you wish to run:
```
import sys
print(sys.path)
```
 