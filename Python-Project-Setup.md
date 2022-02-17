# from scratch
we are going to create a students demo

in windows create folder in workspace and open vscode 
(make sure you have [setup powershell properly](https://github.com/fistralpro/dev_setup/wiki/VSCode-Setup) or you'll not actually activate and get no warnings)  
```
c:\>cd workspace
c:\workspace>mkdir students_demo
c:\workspace>cd students_demo
c:\workspace\students_demo>code .
```

now open terminal in vscode (`ctrl+'`)  
Assuming virtualenv is installed (if not `pip install virtualenv`)  
`python -m virtualenv -p="$env:USERPROFILE\AppData\Local\Programs\Python\Python310\python.exe" env`

now activate the environment  
`.\env\Scripts\activate`

if it all works you should see: `(env) PS C:\Users\fistr\workspace\python\students_demo>`

now lets setup a directory structure 
`mkdir src`    <-- our project will go in here  
`mkdir tests`  <-- out tests will go here

lets create a students package in src  and a corresponding test
`mkdir src\students`  
`touch .\src\students\__init__.py`  
`touch .\src\students\student.py`  
`touch .\tests\test_student.py`  
`echo PYTHONPATH=src > .env`    <-- this will be used for setting a pythonpath used by any extensions
__if touch doesn't work it may be because wsl2 isn't installed TODO check__

We need to enable the pythonpath file so our .vscode/launch.json needs the cwd directory and the env file explicitly set (launch.json is created when you hit the run/debug icon on the left).  Edit it to the below  
```
{
    "version": "0.2.0",
    "configurations": [
        
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "envFile": "${workspaceFolder}/.env",
            "env": {
                "PYTHONPATH": "${workspaceFolder}"
            }
        }
    ]
}
```

Now let's write a simple project
open student.py file in vscode and paste the following:  
```
#!/usr/bin/python
class Person(object):
    def __init__(self, firstname, lastname):
        self.firstname=firstname
        self.lastname=lastname
    
    def full_name(self):
        return(self.firstname + " " + self.lastname)

class Student(Person):
    student_count=0 #class variable
    
    def __init__(self, firstname, lastname, year):
        super().__init__(firstname, lastname)
        self.graduation=year #class instance variable
        Student.student_count+=1
    
    def count_letters_in_name(self):
        return (len(self.firstname)+len(self.lastname))

    def _reset_student_count(self):
        # for testing only, hook to clear the class-level cache.
        Student.student_count=0
```


open test_student.py file in vscode and paste the following:  
```

from students.student import Student
from students.student import Person

import unittest
import sys


class TestStudent(unittest.TestCase):

    def setUp(self):
        print("setup called")
        Student._reset_student_count(self)
        print(Student.student_count)

    def test_person_print_name(self):
        person = Person("john", "smith")
        self.assertEqual("john smith", person.full_name())

    def test_student_count_letters_in_name(self):
        student = Student("john", "smith", 1998)
        self.assertEqual(9, student.count_letters_in_name())

    def test_student_student_count_increments(self):

        Student("john", "smith", 1998)
        Student("alice", "smith", 1999)
        self.assertEqual(2, Student.student_count)


if __name__ == '__main__':
    unittest.main()
```

now we can use the python debugger









# with GIT  
_todo_